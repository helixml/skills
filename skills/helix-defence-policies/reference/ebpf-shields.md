# eBPF Shields (`shield`), Workloads (`sandbox`), and Watches (`watch`)

## Contents
- `shield` policies (HTTP API, Rate limit, Sysctl, BPF-LSM, Custom `.bpf.c`)
- `sandbox` policies (per-service & per-pod confinement)
- `watch` policies (kernel file-open & IP observation)
- Kernel version & capability matrix (and exact fallbacks)
- Copy-pasteable recipes

---

## `shield` policies (HTTP API, Rate limit, Sysctl, BPF-LSM, Custom `.bpf.c`)

`kind: "shield"` (compiled wire kind `shirudo.shield`) configures typed kernel eBPF enforcement
modules on `cyberd` (`partial_ebpf`) and Full Shirudo nodes.

### Exact JSON schema
```json
{
  "shield_id": "block_admin_api",
  "package": "sglang",
  "fixes": ["CVE-2026-82303"],
  "mode": "enforce",
  "target": "auto",
  "min_kernel": "5.15",
  "hook": "cgroup_skb/ingress",
  "ebpf_source": "",
  "required_btf_types": [],
  "http_ports": [8000, 8080],
  "http_deny_paths": ["/admin", "POST /internal/eval"],
  "rate_limit": {
    "count": "requests",
    "paths": ["POST /login", "/api/"],
    "requests_per_period": 100,
    "period": 60,
    "mitigation_timeout": 600,
    "ipv4_prefix": 32,
    "ipv6_prefix": 64
  },
  "block_sysctl_writes": false,
  "block_raw_sockets": false,
  "block_socket_families": [],
  "denied_exec_paths": [],
  "denied_write_paths": [],
  "unit": "sglang.service",
  "cgroup": "/sys/fs/cgroup/system.slice/sglang.service",
  "k8s_namespace": "inference",
  "k8s_pod_labels": { "app": "sglang" },
  "selector_labels": { "tier": ["gpu"] }
}
```

### Supported `hook` values on stock Linux (`stock_ebpf` / `auto`)
| `hook` | Kernel program | Key fields | Needs `lsm=bpf`? |
|---|---|---|---|
| `cgroup_skb/ingress` | `cyberd_http_in` | `http_ports`, `http_deny_paths` and/or `rate_limit` | No (Linux >= 5.8) |
| `cgroup/sysctl` | `cyberd_sysctl` | `block_sysctl_writes: true` | No (5.15+ supported) |
| `lsm/socket_create` | `cyberd_lsm_sock` | `block_raw_sockets`, `block_socket_families` (`0..46`) | **Yes** |
| `lsm/bprm_check_security` | `cyberd_lsm_exec` | `denied_exec_paths` | **Yes** + BTF |
| `lsm/file_open` | `cyberd_lsm_open` | `denied_write_paths` | **Yes** + BTF |

### Hard validation constraints
- **`shield_id`** (required): unique identifier (`^[a-z0-9][a-z0-9_-]{0,47}$`). When multiple policies on a host share a `shield_id`, they merge (`enforce` overrides `observe`, booleans ORed, lists unioned).
- **`mode`** (required): `"enforce"` or `"observe"`. MCP creation tools default an omitted `mode` to `"enforce"`.
- **`fixes`** (optional): regex `^CVE-\d{4}-\d{4,}$`.
- **`http_ports`**: `1..65535`, max **32** ports. **Port `22` is explicitly forbidden** (hardcoded SSH protection).
- **`http_deny_paths`**: `1..64` printable ASCII entries formatted as `"/<path>"` or `"<METHOD> /<path>"`.
  - Minimum path length is 2, except bare `"/"` (or `"<METHOD> /"`), which is accepted **only when `http_ports` is non-empty**: it drops every HTTP request on those ports (a whole-port HTTP block). Without `http_ports` it is rejected (it would block HTTP on every port).
  - Use a k8s-scoped (`k8s_namespace`) bare-`"/"` shield to block a pod's HTTP port: host firewall `inbound.deny` rules hook the host input chain and never reach pod/container listeners on their own IP (that traffic is forwarded), while they do drop any host-network listener sharing the port number. Non-HTTP traffic (e.g. TLS) on the port still passes.
  - LPM trie wire key budget is **<= 44 bytes** (keep method + path concise).
  - Works on loopback, Docker bridges, and host NICs (behind TLS termination). Captures up to 384B of HTTP headers for forensics while automatically stripping `Authorization`, `Cookie`, API keys, and secret query parameters.
- **`rate_limit`** (built-in per-source rate limiter; `hook` defaults to `cgroup_skb/ingress` and `http_deny_paths` may then be empty). Names follow Cloudflare rate limiting rules. Pick **what to count** first:

  | `count` | Counts | Limit field | Needs | Use for |
  |---|---|---|---|---|
  | `requests` (default) | plain-HTTP request lines matching `paths` | `requests_per_period` | — (wildcard port allowed) | API / login hammering |
  | `responses` | responses with a status in `response_statuses` (1..8, e.g. `[401,403]`) answering a request matching `paths` | `requests_per_period` | `http_ports` | brute force: successful logins never count |
  | `connections` | new TCP connections (bare SYN) | `requests_per_period` | `http_ports` | TLS ports (kernel can't read paths) |
  | `concurrent` | open TCP connections held at once | `max_concurrent` (no `period`) | `http_ports` | slow-loris, connection hogging |
  | `bytes` | inbound bytes | `bytes_per_period` (1..4e9) | `http_ports` | upload floods |

  - `period` `1..86400` s. `algorithm`: `sliding` (default; Cloudflare-style estimate, no edge bursts), `fixed` (resets each period), `token_bucket` (steady refill of limit/period, `burst` = bucket size, default = the limit).
  - `second_limit` `{requests_per_period|bytes_per_period, period}`: an extra, longer limit (e.g. 1000/hour), counted in fixed windows; its period and limit must exceed the first.
  - `mitigation_timeout` `0..86400` s: `0` throttles (drops only the excess in the window; for `concurrent`, refuses connections over the cap), `>0` blocks the client. `escalate: {max_timeout}` (≤ 604800) doubles the block per repeat offence up to `max_timeout`; strikes are forgotten after `max_timeout` without an offence.
  - `ipv4_prefix` (0 or 8..32, default 32) / `ipv6_prefix` (0 or 16..128, default 64) group clients; `0` = everyone shares one bucket (a cap on the whole port, per IP family).
  - `exempt`: ≤64 IPs/CIDRs never counted (health checks, office, tailnet `100.64.0.0/10` + `fd7a:115c:a1e0::/48`).
  - `promote` `{min_triggers, min_hosts, within, deny_for}` (portal only): when a client trips the limit that often across that many hosts, the portal **proposes** (Action ledger, needs approval) a fleet-wide firewall deny. Never auto-applied.
  - `tests` (portal only, ≤20): `{name, src, request?, status?, port?, rate?|concurrent?, expect: "limited"|"allowed"}` — evaluated at save; a failing test rejects the policy and the editor shows pass/fail live.
  - **Host-wide per port only:** `rate_limit` cannot be combined with `unit`, `cgroup`, `k8s_namespace` or `k8s_pod_labels` (rejected) — the kernel rules are shared by every cgroup on the port. Use `selector_labels` to pick hosts.
  - **Capability gate:** a host must advertise `rate_limit` (and `rate_limit_responses` / `rate_limit_concurrent` for those modes) or the rollout is refused / stays unverified with a `degraded_reason` — upgrade cyberd first.
  - `token_bucket` is limited to 1e9 units per second and `burst` ≤ 4,294,967,295. Rule IDs are derived from `shield_id`; changing a rule's definition resets its clients' windows and blocks.
  - The managed "Rate-limit offenders" firewall policy only changes through the offenders endpoints (`/api/ptaas/defence/rate-limit/offenders/{block,dismiss,unblock}`); generic policy edits return 409. Blocks expire on their own; the guard refuses (and lifts) blocks covering the portal or node management IPs.
  - **Gotchas:** the kernel sees the TCP peer, so behind a proxy/LB all clients look like the proxy — limit the client-facing port. Port `22` and `cyberd_mgmt_ports` are never counted; requests denied by `http_deny_paths` are not counted. `responses` and `concurrent` attach two extra programs (`cyberd_http_out` cgroup_skb/egress, `cyberd_rl_ops` sock_ops); a kernel that rejects them reports it in status and keeps the other limits. 65,536 tracked clients per host (LRU).
  - Telemetry: one `rate_limited` / `rate_limit_observed` event per client per period (detail names the block and repeat offence), per-packet totals in the counters of the same names, and per-shield peak percentiles + top clients in heartbeat `rate_limits` — the editor turns them into a suggested limit.
- **`block_socket_families`**: integer Linux address families `0..46` (e.g., `10` = `AF_INET6`, `17` = `AF_PACKET`). Kernel sockets (`kern != 0`) are always allowed.
- **`ebpf_source`** (inline C source) & **`target: "full_shirudo"`**:
  - **Requires a verified Full Shirudo node** (rejected on `partial_ebpf`).
  - Max **64 KiB**, no NUL bytes.
  - Statically rejects forbidden helpers: `bpf_probe_write_user`, `bpf_override_return`, `bpf_send_signal`, `bpf_send_signal_thread`.
  - Custom compiled `.bpf.o` ELFs also enforce `< 50,000` verified BPF instructions.

---

## `sandbox` policies (per-service & per-pod confinement)

`kind: "sandbox"` (compiled wire kind `shirudo.sandbox`, base package `app-sandbox`) confines one or
more named workloads on a host or Kubernetes cluster.

### Exact JSON schema
```json
{
  "mode": "enforce",
  "networks": {
    "corp": ["10.0.0.0/8"],
    "deny_c2": ["198.51.100.0/24"]
  },
  "deny_cidrs": ["203.0.113.5/32"],
  "fixes": ["CVE-2025-12345"],
  "selector_labels": { "role": ["worker"] },
  "sandboxes": [
    {
      "id": "api_worker",
      "mode": "enforce",
      "paths": ["/usr/bin/api-worker"],
      "exec": ["helper_sandbox_id"],
      "exec_restrict": true,
      "network": ["@corp", "10.1.0.0/16"],
      "network_restrict": true,
      "deny_create": ["*.sh"],
      "deny_rename": [".env*"],
      "deny_write": ["id_rsa"],
      "unit": "api-worker.service",
      "exec_paths": ["/usr/bin/api-worker"],
      "deny_write_paths": ["/etc/app"],
      "restart_on_apply": false,
      "egress_deny": ["169.254.169.254/32"],
      "cgroup": "/sys/fs/cgroup/system.slice/api-worker.service",
      "k8s_namespace": "prod",
      "k8s_pod_labels": { "app": "worker" }
    }
  ]
}
```

### Key rules & Partial eBPF vs Full Shirudo differences
- **Limits**: max **32** `sandboxes`, **128** `networks`, **64** patterns, **64** paths (`exec_paths`/`deny_write_paths`), 32B per side of a glob `*`.
- **`id`**: unique per policy (`^[a-z0-9][a-z0-9_-]{0,47}$`). Duplicate IDs across different policies on the same host are auto-disambiguated (`-2`, `-3`).
- **`paths` is optional** when any workload scope (`unit`, `cgroup`, `k8s_namespace`) is set — you do not need to guess a container's binary path to confine a Kubernetes pod.
- **Special network group names**: network groups named `deny`, `block`, `blocked`, or prefixed `deny_`/`block_` are projected into Force Field `outbound.deny_to` (or `watch_to` in observe mode). Reference named groups inside `network` with `@name`.
- **Full Shirudo only fields**: basename globs `deny_create`, `deny_rename`, `deny_write` (max 1 `*`) only enforce on Full Shirudo; on `partial_ebpf` use `deny_write_paths` (absolute paths) instead and check `partial_ebpf_notes` in `/preview`.
- **Symlink/copy-proof inode matching**: on `cyberd`, `exec_paths` and `deny_write_paths` resolve `(cgroup_id, s_dev, i_ino)` in kernel BPF-LSM maps so symlinks cannot bypass them.

---

### Sandbox egress (`egress_restrict`, `egress_allow`, `egress_deny`) — cyberd ≥ 0.7.0

> cyberd ≤ 0.6.0 did **not** enforce sandbox egress: a restrict sandbox blocked nothing and its
> `egress_deny` entries leaked host-wide. Upgrade hosts to ≥ 0.7.0 before relying on it.

- Each sandbox with egress rules gets its own `sandbox_net` instance at each of its cgroups
  (covering descendants): `connect4`, `connect6` (native and `::ffff:` mapped), and `sendmsg4` /
  `sendmsg6` for unconnected UDP. Processes outside the sandbox are never affected; sandbox
  entries never become host-wide firewall rules.
- Targets: `unit` resolves to its real systemd ControlGroup (any slice); `cgroup` must be a leaf
  service/scope; `k8s_*` selectors resolve to pod cgroups. A sandbox is refused (status note) if it
  has no selector, or resolves to `/`, cyberd's own cgroup or an ancestor, a slice, or a cgroup
  containing other units.
- `egress_restrict: true` is **default-deny**: a new connect/sendmsg is denied unless the
  destination matches `egress_allow`. Loopback (127/8, `::1`, `::ffff:127/104`) is always allowed.
  An empty allowlist also blocks non-loopback DNS — allow the resolver or rely on a local stub.
  Longest prefix wins; deny wins a tie. Without restrict, only `egress_deny` blocks.
- `mode: enforce` returns EPERM and, after the dead-man confirms, aborts established outbound TCP
  and connected-UDP sockets of the sandbox whose peer is no longer allowed (attributed by kernel
  socket cgroup id, Linux ≥ 5.7; only ephemeral-local-port sockets not owned by a listener — inbound
  sessions are kept and counted as `cleanup.preserved_inbound`). Loopback, the portal and the k8s
  apiserver are never touched. `mode: observe` only reports (`egress_observed`); switching modes
  needs no reload.
- Service restarts recreate the cgroup and drop kernel links: cyberd reports `degraded`
  immediately and re-attaches within ~10 s (and before every heartbeat). A stopped service shows
  `not_running`.
- Status: heartbeat `extensions.sandboxes` carries one summary per sandbox — `state`
  (`enforced` only when every hook is live on every existing cgroup; else `degraded`, which blocks
  rollout verification, `not_running`, or `failed`), `mode`, `default_deny`, rule counts, counters,
  per-cgroup `coverage`, `limitations`, `cleanup`. The portal stores it as
  `shirudo_state.sandboxes`.
- Upgrades: when a cyberd upgrade changes how policy is enforced, the committed bundle is replayed
  once under the dead-man even with an unchanged sequence/digest.
- Limitations (reported, not enforced): raw/packet sockets, unprivileged ICMP ping sockets, SCTP,
  sockets inherited/passed from outside the sandbox, and sockets created before a process was moved
  into it. When cleanup is unavailable (kernel < 5.7 without host PIDs) established connections are
  not re-judged.

## `watch` policies (kernel file-open & IP observation)

`kind: "watch"` (compiled wire kind `shirudo.watch`, base package `kernel-obs`) is **always
observe-only** — it never blocks traffic or file opens.

```json
{
  "ips": ["198.51.100.42/32"],
  "files": [
    { "pattern": "ssh/authorized_keys", "write_only": true }
  ],
  "host_files": [
    { "path": "/etc/shadow", "write_only": false },
    { "path": "/etc/ssh/sshd_config", "write_only": false }
  ],
  "selector_labels": { "env": ["prod"] }
}
```

- **`host_files`**: absolute paths on `partial_ebpf` (`cyberd`), max **256** entries. Tracked via `kprobe/security_file_open` (`cyberd_obs_open`, map `cyberd_watched_inodes` tags `0x10000+`). **Note:** `write_only` is ignored on `partial_ebpf` (all opens are recorded).
- **`files`**: Full Shirudo `file-watch.list` patterns (max 1 slash, no `..`).
- **`ips`**: CIDRs/IPs watched for outbound/inbound contact.
- Merging multiple `watch` policies unions all lists; read+write wins over `write_only`.

---

## Kernel version & capability matrix (and exact fallbacks)

Always check a host's kernel via `cyberd selftest` or `POST /defence/policies/{id}/preview` before
rolling out `shield` or `sandbox` policies in `enforce` mode:

| Feature / Hook | Kernel requirement | Missing capability behavior on `cyberd` |
|---|---|---|
| `flow_map` (`connect4`, `sendmsg4`, `sock_ops`) | Linux >= 5.5 | Loads each sub-program individually; falls back to `/proc/net` scan if a hook is rejected. `cyberd_flows` falls back from `LRUHash` to `Hash`. |
| `obs_watch` (`raw_tp/sched_process_exec`, `kprobe/security_file_open`) | Linux >= 5.5 + `/sys/kernel/btf/vmlinux` | `obs_exec` needs **no** tracefs/debugfs. Linux < 5.5 uses `bpf_probe_read` instead of `bpf_probe_read_kernel`. |
| `http_shield` (`cgroup_skb/ingress`) | Linux >= 5.8 (BPF ringbuf) | Fails cleanly if ringbuf unsupported; does **not** need `lsm=bpf`. |
| `cve_shield` (`cgroup/sysctl`) | Linux >= 5.15 | On **Linux 5.15–5.16** (`< 5.17`), `LegacyCgroupSysctl` mode runs automatically: enforcement works identically, but events emit `pid=0, uid=0, comm=""` because kernels < 5.17 lack task helpers in `BPF_PROG_TYPE_CGROUP_SYSCTL`. |
| `tc_ingress` (`TCX`) | Linux >= 6.6 | Returns `ErrTCXUnsupported` on `< 6.6` and falls back seamlessly to nftables `ff_input`. |
| `lsm_sandbox` (`lsm/bprm_check_security`, `lsm/file_open`, `lsm/socket_create`) | `CONFIG_BPF_LSM=y` + `bpf` in `/sys/kernel/security/lsm` + BTF | **Observe mode:** degrades to `obs_watch` only (never writes systemd drop-ins). **Enforce mode (`sandbox`):** degrades to systemd drop-in (`/etc/systemd/system/<unit>.service.d/50-cyberd.conf` with `NoExecPaths`/`ExecPaths`/`ReadOnlyPaths`) + `obs_watch`. **Enforce mode (`shield` LSM):** fails apply **honestly** instead of pretending to enforce. `cyberd` never modifies GRUB. |

---

## Copy-pasteable recipes

### 1. HTTP API Shield (block dangerous SGLang / Jupyter endpoints without restarting the app)
```json
{
  "name": "Block inference admin endpoints",
  "kind": "shield",
  "selector": {},
  "spec": {
    "shield_id": "inference_http_shield",
    "package": "sglang",
    "fixes": ["CVE-2026-82303"],
    "mode": "enforce",
    "target": "auto",
    "hook": "cgroup_skb/ingress",
    "http_ports": [8000, 8888],
    "http_deny_paths": [
      "POST /update_weights_from_disk",
      "POST /api/terminals",
      "/internal/debug"
    ],
    "k8s_namespace": "inference",
    "k8s_pod_labels": { "app": "sglang" }
  }
}
```

### 1b. Per-IP rate limit (login brute force + TLS connection floods)
Defaults to `enforce` (use `"mode": "observe"` if you want to dry-run `rate_limit_observed` events first):
```json
[
  {
    "kind": "shield",
    "name": "login-rate-limit",
    "spec": {
      "shield_id": "login-rate-limit",
      "package": "web",
      "mode": "enforce",
      "http_ports": [8080],
      "rate_limit": {
        "count": "responses",
        "paths": ["POST /login", "POST /api/auth/"],
        "response_statuses": [401, 403],
        "requests_per_period": 10,
        "period": 60,
        "mitigation_timeout": 600,
        "escalate": { "max_timeout": 86400 },
        "exempt": ["100.64.0.0/10"],
        "tests": [
          { "name": "attacker", "src": "203.0.113.5", "request": "POST /login", "status": 401, "rate": 30, "expect": "limited" },
          { "name": "tailnet", "src": "100.100.1.2", "request": "POST /login", "status": 401, "rate": 30, "expect": "allowed" }
        ]
      }
    }
  },
  {
    "kind": "shield",
    "name": "tls-connection-rate",
    "spec": {
      "shield_id": "tls-connection-rate",
      "package": "web",
      "mode": "enforce",
      "http_ports": [443],
      "rate_limit": { "count": "connections", "requests_per_period": 200, "period": 10 }
    }
  }
]
```

### 2. Zero-reboot Sysctl Write Guard (works on Linux 5.15 LTS+)
```json
{
  "name": "Block runtime sysctl writes",
  "kind": "shield",
  "selector": { "env": ["prod"] },
  "spec": {
    "shield_id": "block_sysctl_writes",
    "mode": "enforce",
    "hook": "cgroup/sysctl",
    "block_sysctl_writes": true
  }
}
```

### 3. BPF-LSM Raw Socket & Dangerous Exec Blocker (requires `bpf` in `/sys/kernel/security/lsm`)
```json
{
  "name": "Block raw sockets in worker pods",
  "kind": "shield",
  "selector": {},
  "spec": {
    "shield_id": "worker_no_raw_sock",
    "mode": "enforce",
    "hook": "lsm/socket_create",
    "block_raw_sockets": true,
    "block_socket_families": [17],
    "k8s_namespace": "workers",
    "k8s_pod_labels": { "app": "job-runner" }
  }
}
```

### 4. Workload Sandbox (systemd service or Kubernetes pod confinement)
```json
{
  "name": "Confine billing worker",
  "kind": "sandbox",
  "selector": {},
  "spec": {
    "mode": "enforce",
    "networks": { "internal": ["10.0.0.0/8"] },
    "sandboxes": [
      {
        "id": "billing_worker",
        "k8s_namespace": "billing",
        "k8s_pod_labels": { "app": "billing-worker" },
        "network_restrict": true,
        "network": ["@internal"],
        "egress_deny": ["169.254.169.254/32"],
        "deny_write_paths": ["/etc/billing/keys"]
      }
    ]
  }
}
```

### 5. Kernel File & IP Watch (always observe-only)
```json
{
  "name": "Watch sensitive host files and IOC IP",
  "kind": "watch",
  "selector": {},
  "spec": {
    "ips": ["198.51.100.99/32"],
    "host_files": [
      { "path": "/etc/shadow", "write_only": false },
      { "path": "/root/.ssh/authorized_keys", "write_only": false }
    ]
  }
}
```
