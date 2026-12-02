# Network Protection & Firewall (`firewall`) Policies

## Contents
- Exact JSON schema & limits
- SSH anti-lockout rules
- Workload-scoped outbound rules
- How `cyberd` enforces network rules (nftables, eBPF, SOCK_DESTROY)
- HA Kubernetes lifelines & default-drop DNS
- Observe mode vs enforce mode & multi-policy merging
- Copy-pasteable recipes

---

## Exact JSON schema & limits

`kind: "firewall"` (compiled wire kind `shirudo.firewall`, base package `force-field-nft`) is
supported on **`partial_ebpf` (`cyberd`) hosts only** — it is rejected on `full_shirudo` nodes.

```json
{
  "mode": "observe",
  "allow_no_ssh": false,
  "allow_restricted_ssh": false,
  "selector_labels": { "env": ["prod"] },
  "inbound": {
    "mode": "observe",
    "default": "accept",
    "deny_from": ["203.0.113.0/24"],
    "allow": [
      {
        "proto": "tcp",
        "ports": [22, 443],
        "from": ["10.0.0.0/8"],
        "description": "Corp SSH and HTTPS"
      }
    ],
    "deny": [
      {
        "proto": "tcp",
        "ports": [3306],
        "from": ["0.0.0.0/0"],
        "description": "Block external MySQL"
      }
    ],
    "allow_no_ssh": false,
    "allow_restricted_ssh": false,
    "log": true
  },
  "outbound": {
    "mode": "observe",
    "default": "accept",
    "deny_to": ["198.51.100.1/32"],
    "watch_to": ["198.51.100.2/32"],
    "allow": [
      {
        "proto": "tcp",
        "ports": [443],
        "to": ["10.0.0.0/8"],
        "description": "Internal HTTPS only"
      }
    ],
    "deny": [
      {
        "proto": "tcp",
        "ports": [25],
        "to": ["0.0.0.0/0"],
        "description": "Block outbound SMTP"
      }
    ],
    "log": true,
    "unit": "payments.service",
    "cgroup": "/sys/fs/cgroup/system.slice/payments.service",
    "k8s_namespace": "payments",
    "k8s_pod_labels": { "app": "api" },
    "workload": "api"
  }
}
```

### Hard validation limits
- `mode`, `inbound.mode`, `outbound.mode`: `"observe"`, `"enforce"`, or `""` (inherits top-level `mode`).
- `inbound.default`: `"accept"` or `"drop"`. `outbound.default`: `"accept"`, `"drop"`, or `""`.
- `proto`: `"tcp"` or `"udp"`.
- `ports`: integers `1..65535`, max **64** ports per rule.
- `allow` / `deny`: max **64** rules per list.
- `deny_from`, `deny_to`, `watch_to`, `from`, `to`: valid IPv4/IPv6 addresses or CIDRs, max **1024** addresses per list.
- `description`: max **120** characters, no control characters.

---

## SSH anti-lockout rules

The policy compiler enforces three anti-lockout invariants before any bundle is built:

1. **`inbound.deny_from` never accepts `0.0.0.0/0` or `::/0`.** Use `inbound.default: "drop"` with explicit `inbound.allow` rules instead.
2. **`inbound.default: "drop"` or any `inbound.deny` rule hitting TCP/22 requires an explicit TCP/22 allow rule**:
   - If TCP/22 is allowed only from specific CIDRs (not `0.0.0.0/0`), you must set `"allow_restricted_ssh": true` (top-level or inside `inbound`).
   - If TCP/22 is omitted completely, you must set `"allow_no_ssh": true` (top-level or inside `inbound`).
3. **Runtime SSH port detection**: on the host, `cyberd` scans `/proc/net/tcp{,6}` for `LISTEN` sockets owned by `sshd*` and automatically protects those ports in `ff_input`, `ff_output` (established replies), `cyberd_mgmt_ports`, `SOCK_DESTROY`, and the 90s dead-man's switch self-check (`127.0.0.1:<sshPort>`).

> **Gotcha — `inbound` rules are host-level only.** `inbound.deny` / `inbound.default` render in the host `ff_input` (input hook). Kubernetes pods and containers listening on their **own IP** receive traffic via forward (or output from host-network processes such as a hostNetwork ingress controller), so a port deny never reaches them — but it **does** drop any host-network listener on the same port number (e.g. a hostNetwork `ingress-nginx :80`). To block a pod's HTTP port, use a k8s-scoped HTTP shield with `http_ports: [<port>]` and `http_deny_paths: ["/"]` (see [ebpf-shields.md](ebpf-shields.md)). There is no per-pod inbound block for non-HTTP ports yet.

---

## Workload-scoped outbound rules

Inside `outbound`, you can optionally narrow egress rules to a specific workload:

| Field | Format / validation | Enforced by |
|---|---|---|
| `unit` | Systemd unit matching `^[A-Za-z0-9:_.@\-]{1,200}\.service$` | `cgroup/connect4,6` on the unit's cgroup |
| `cgroup` | Absolute path under `/sys/fs/cgroup/...` | `cgroup/connect4,6` on that cgroup |
| `k8s_namespace` | Kubernetes DNS label (`payments`, `prod`, etc.) | `cyberd` K8s resolver walks pod cgroups in namespace |
| `k8s_pod_labels` | Map of `key: value` pod labels (`{"app":"api"}`) | Combined with `k8s_namespace` to select matching pod cgroups |
| `workload` | Display/logical workload identifier | Topology & metric attribution |

**Important merge caveat:** `MergeForceFieldPlans` keeps only the **first non-empty**
`outbound.{unit,cgroup,k8s_namespace,k8s_pod_labels,workload}` when multiple `firewall` policies
apply to the same host. If you need independent egress rules for two different services/pods on the
same host, put them in `sandbox` policies (`sandboxes[]`) or `shield` policies rather than two
separate workload-scoped `firewall` policies.

---

## How `cyberd` enforces network rules (nftables, eBPF, SOCK_DESTROY)

A `firewall` policy is enforced across **three cooperating kernel layers** without disturbing other
firewall tools (kube-proxy, Cilium, Calico, Flannel, UFW, firewalld):

### 1. Single owned nftables table: `table inet helix_cyberd`
Applied atomically via `nft -f -` (pre-checked with `nft -c -f -`). Never touches any other table.

- **`ff_input` (`hook input priority filter - 10`)**:
  1. `iifname "lo" accept`
  2. If enforced outbound denies exist — **BEFORE** outbound reply accept: accept replies for portal, K8s control ports, and `outbound.allow`; **drop** replies matching `outbound.deny` / `outbound.deny_to` so existing outbound tunnels are cut in both directions.
  3. `ct state established,related ct direction reply accept` (preserves return packets of allowed outbound connections initiated by this host)
  4. Auto-detected `sshd` ports (`accept`, unless `allow_no_ssh` or `allow_restricted_ssh`)
  5. HA K8s lifelines (if running on a K8s node)
  6. `inbound.deny_from` (drop via `ff_drop` in enforce; rate-limited log `helix-ff-watch-in: ` in observe) → `inbound.allow` → `inbound.deny` — evaluated **BEFORE** any blanket `established,related` accept so existing unauthorized inbound sessions (including non-allowlisted SSH) are severed immediately
  7. When `inbound.default != "drop"`: `ct state established,related accept`
- **`ff_output` (`hook output priority filter - 10`)**:
  1. `oifname "lo" accept`
  2. Portal lifeline (`PortalURL` resolved IPs + `$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT`)
  3. HA K8s lifelines (on K8s nodes)
  4. `sshd` server reply lifeline (`tcp sport <ssh> ct state established ct direction reply accept`)
  5. `outbound.allow`
  6. Enforced `outbound.deny` & `outbound.deny_to` **BEFORE** established accept (cuts live tunnels immediately)
  7. Default-drop DNS accept (if `outbound.default == "drop"`) + reply-only `ct state established,related ct direction reply accept` (or standard `ct state established,related accept` when `default == "accept"`)
  8. Observe-mode log rules (`helix-ff-watch-out: `)
- **`ff_forward` (`hook forward priority filter - 10; policy accept`)**:
  - Emitted when enforced `outbound.deny_to`, CIDR-scoped `outbound.deny`, or `inbound.deny_from` exist. Blocks bridge-routed container/pod tunnels without breaking general pod-to-pod CNI traffic.
- **`ff_drop`**:
  - Logs via NFLOG group `42` (prefix `"cyberd-drop "`, 96B snaplen, 5/s burst 10) then unconditionally runs `counter drop`. If kernel lacks `nfnetlink_log`, `cyberd` automatically strips `LogGroup` and applies plain `drop` rules.

### 2. eBPF hooks (`cgroup_net` & `tc_ingress`)
- **`cgroup/connect4` & `cgroup/connect6`** (`cyberd_cg_conn4`, `cyberd_cg_conn6`): LPM trie (`cyberd_egress_v4`) with per-rule action (`allow|deny|watch`) and mode (`observe|enforce`). Enforced deny returns `0` (`EPERM`); emits `EventConnect` to `cyberd_events` ringbuf. *(Note: `connect6` filters IPv4-mapped `::ffff:a.b.c.d`; native IPv6 is handled by nftables `table inet helix_cyberd`.)*
- **`tc_ingress` via TCX** (`cyberd_tc_in`, Linux **>= 6.6**): fast ingress `deny_from` LPM lookup (`cyberd_deny_v4`), bypasses `cyberd_mgmt_ports`, returns `TC_ACT_UNSPEC` (`-1` / `TCX_NEXT`) on pass so Cilium/Calico/Flannel TC programs still run. On Linux < 6.6, falls back seamlessly to nftables `ff_input`.

### 3. Parallel multi-netns `SOCK_DESTROY` (active tunnel termination)
Immediately after the dead-man's switch `SelfCheck` confirms a new enforced ruleset, `cyberd` runs
pure-Go `NETLINK_SOCK_DIAG` (`SOCK_DESTROY=21`, 5s timeout):
- Sweeps the host network namespace first, then walks `/host/proc/<pid>/ns/net` (or `/proc`) across
  **4 parallel workers** (`LockOSThread` + `setns(CLONE_NEWNET)`) to kill already-established TCP
  connections (including unauthorized inbound sessions under `inbound.default: "drop"`, e.g. non-allowlisted SSH) that violate the new rule.
- Never kills loopback, portal, SSH (unless opted out), K8s control ports `{2379, 2380, 6443, 10250}`, explicit allows, port 53 under `outbound.default: "drop"`, or observe-only rules.

---

## HA Kubernetes lifelines & default-drop DNS

When `cyberd` detects a Kubernetes node (`K8sNode == true`), `ff_input`, `ff_output`, and
`SOCK_DESTROY` automatically preserve:
- **TCP `{2379, 2380, 6443, 10250}`** — etcd client/peer, kube-apiserver, kubelet (both new and established replies).
- **UDP `{8472, 51820, 51821}`** — Flannel/Cilium VXLAN and WireGuard overlay tunnels.

When `outbound.default == "drop"` (enforce mode):
- `cyberd` emits `udp dport 53 accept` and `tcp dport 53 accept` **AFTER** explicit `outbound.deny`
  and `outbound.deny_to` rules. That keeps `PortalURL` resolution and CoreDNS working automatically,
  while an explicit deny on port 53 or a specific DNS server CIDR still wins.

---

## Observe mode vs enforce mode & multi-policy merging

- **Observe (`"mode": "observe"`)**:
  - `default: "drop"` is simulated as `accept` (log-only).
  - `outbound.deny_to` is projected into `outbound.watch_to`.
  - Hits appear in `enforce.watched.calls` and `GET /defence/enforcement/events` without dropping traffic.
- **Mixed-mode isolation**:
  - Inbound and outbound modes (`inbound.mode`, `outbound.mode`) are evaluated independently, and every eBPF map entry carries its own `Mode` byte (`0=observe`, `1=enforce`).
- **Switching `observe` → `enforce` (`POST /defence/policies/{id}/mode`)**:
  - Legacy watch-only firewalls (only `outbound.watch_to`, no enforcing rules) automatically promote `watch_to` → `deny_to`. Switching back to `observe` projects `deny_to` back to `watch_to` without losing entries.
- **Merging multiple policies on one host**:
  - Strictest wins: any `default: "drop"` overrides `"accept"`; any `"enforce"` overrides `"observe"`. All address/allow/deny lists are unioned and deduplicated.

---

## Copy-pasteable recipes

### 1. Emergency IP ban (inbound + outbound, start in `observe` or go straight to `enforce`)
```json
{
  "name": "Block suspected C2 IP",
  "kind": "firewall",
  "selector": {},
  "spec": {
    "mode": "enforce",
    "inbound": { "default": "accept", "deny_from": ["198.51.100.42/32"], "log": true },
    "outbound": { "default": "accept", "deny_to": ["198.51.100.42/32"], "log": true }
  }
}
```

### 2. SSH allowlist + default-drop inbound (bastion/corp CIDR only)
```json
{
  "name": "Restrict SSH and HTTPS ingress",
  "kind": "firewall",
  "selector": { "env": ["prod"] },
  "spec": {
    "mode": "observe",
    "allow_restricted_ssh": true,
    "inbound": {
      "default": "drop",
      "allow": [
        { "proto": "tcp", "ports": [22], "from": ["203.0.113.10/32"], "description": "Bastion SSH" },
        { "proto": "tcp", "ports": [443], "from": ["0.0.0.0/0"], "description": "Public HTTPS" }
      ],
      "log": true
    }
  }
}
```

### 3. Workload-scoped Kubernetes egress block (block IMDS + external SMTP for `payments` pods)
```json
{
  "name": "Payments pod egress guard",
  "kind": "firewall",
  "selector": {},
  "spec": {
    "mode": "observe",
    "outbound": {
      "default": "accept",
      "k8s_namespace": "payments",
      "k8s_pod_labels": { "app": "api" },
      "deny_to": ["169.254.169.254/32"],
      "deny": [
        { "proto": "tcp", "ports": [25, 465, 587], "to": ["0.0.0.0/0"], "description": "Block SMTP" }
      ],
      "log": true
    }
  }
}
```

### 4. Default-drop outbound (allow only HTTPS to internal CIDRs; DNS + portal + K8s lifelines stay alive)
```json
{
  "name": "Strict egress allowlist",
  "kind": "firewall",
  "selector": { "tier": ["isolated"] },
  "spec": {
    "mode": "observe",
    "outbound": {
      "default": "drop",
      "allow": [
        { "proto": "tcp", "ports": [443], "to": ["10.0.0.0/8"], "description": "Internal APIs" }
      ],
      "log": true
    }
  }
}
```
