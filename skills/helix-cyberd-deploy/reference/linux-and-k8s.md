# Installing `cyberd` on Linux Hosts and Kubernetes Clusters

## Contents
- Creating the portal asset & minting an enrollment token
- Standalone Linux host install (`cyberd-install.sh`)
- Systemd units, capabilities & roles (`shield` vs `canary`)
- Kubernetes install (Helm chart `oci://ghcr.io/helixml/charts/cyberd`)
- Config, state, runtime directories & environment variables
- Node labels (`/etc/cyberd/node-labels.env`)
- Upgrades & clean uninstall

---

## Creating the portal asset & minting an enrollment token

1. **Create the asset** (`provider: "shirudo"`, `kind: "host"`):
   ```bash
   ASSET_ID=$(curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/assets" \
     -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
     -d '{
       "name": "prod-api-01",
       "kind": "host",
       "provider": "shirudo",
       "endpoint": "prod-api-01.internal",
       "consents": ["inspect", "enforce"],
       "consent_ref": "shirudo-active-enforcement"
     }' | jq -r .asset.id)
   ```
   *(Do **not** pass `secret` for `shirudo` assets — the portal mints a single-use `she_...` enrollment token and exchanges it for a per-node `shk_...` bearer token + Ed25519 keypair.)*

2. **Generate the onboarding bundle / token** (15-minute TTL):
   - REST: `POST $CYBER_URL/api/ptaas/defence/assets/$ASSET_ID/shirudo/bundle` or `GET .../shirudo/install-prompt`
   - MCP: `defence_shirudo_install_instructions(asset_id)`

---

## Standalone Linux host install (`cyberd-install.sh`)

Served by the portal at `$CYBER_URL/cyberd-install.sh` (alias
`$CYBER_URL/api/ptaas/defence/cyberd/v1/install.sh`, response header `X-Script-SHA256`).
Full Shirudo (TPM 2.0) hosts use `force-field-install.sh` instead — see
[full-shirudo-and-bundles.md](full-shirudo-and-bundles.md).

```bash
export CYBERD_ENROLL_TOKEN='she_...'
curl --proto '=https' --tlsv1.2 -fsSL "$CYBER_URL/cyberd-install.sh" \
  | sudo --preserve-env=CYBERD_ENROLL_TOKEN bash -s -- --url "$CYBER_URL"
```

What it does, in order:
1. Requires root + Linux + amd64/arm64; reads the token **before** downloading anything.
2. Resolves `ghcr.io/helixml/cyberd-packages:<version>` anonymously (public) and picks
   `.deb` (dpkg) → `.rpm` (rpm) → `.apk` (apk) → static `cyberd-linux-<arch>`.
3. Verifies the download against the OCI layer digest **and** the release `SHA256SUMS`.
4. Installs it, creates `/etc/cyberd` + `/var/lib/cyberd` (`0700`), and runs
   `printf '%s\n' "$TOKEN" | cyberd install --url … --enroll-token-file - --roles …`
   (`printf` is a builtin, so the token is never in any argv or file).
5. `cyberd install` writes and starts `cyberd.service` + `cyberd-watchdog.timer`.

### Flags & environment
| Flag / env | Purpose |
|---|---|
| `install` (default) / `upgrade` / `uninstall` | Action. `install` on an enrolled host (`/etc/cyberd/config.json` present) upgrades in place without a token. |
| `CYBERD_ENROLL_TOKEN` env | Token source #1 for non-interactive installs (`sudo --preserve-env=CYBERD_ENROLL_TOKEN`). |
| `--enroll-token-file <path>` | Token source #2; the file is deleted after a successful enrollment. |
| *(interactive)* | Without either, prompts on `/dev/tty` with echo off. |
| `--enroll-token <tok>` | **Refused** — tokens never ride in argv. |
| `--url <portal>` | Portal base URL (default `https://cyber.helix.ml`). |
| `--version <ver>` | Release tag in `cyberd-packages` (default `latest`). |
| `--roles shield\|canary\|shield,canary` | Default `shield`. |
| `--method auto\|package\|binary` | Force native package or static binary. |
| `--reenroll` | Enroll again on an already-enrolled host. |
| `--purge` | With `uninstall`: also delete `/etc/cyberd` and `/var/lib/cyberd`. |

Gotchas:
- If `sudo` refuses `--preserve-env` (restrictive sudoers), drop the `export` and run
  `curl … | sudo bash -s -- --url …` interactively — it prompts for the token.
- Without systemd (Alpine/OpenRC, containers) cyberd is installed and enrolled but you must
  run `cyberd run` under your own init system.
- `.apk` packages are unsigned; `apk add --allow-untrusted` is safe only because step 3 verified them.

### Direct `cyberd install` (binary already on the host, e.g. air-gapped)
```bash
sudo cyberd install \
  --api "$CYBER_URL" \
  --enroll-token-file /tmp/cyberd.tok \
  --roles shield,canary
```
Token prefix routing inside `cyberd install`:
- `she_...` → `POST /api/ptaas/defence/shirudo/v1/enroll` (burns token atomically, writes `/etc/cyberd/config.json`, `/etc/cyberd/node_ed25519.pem`, `/etc/cyberd/authority.json`, `/etc/cyberd/node-labels.env`)
- `cwe_...` → `POST /api/ptaas/canary-agent/enroll` (canary enrollment)
- `cw_...` → direct canary bearer token

---

## Systemd units, capabilities & roles (`shield` vs `canary`)

`cyberd install` writes two systemd units under `/etc/systemd/system/`:

1. **`cyberd.service`** (`Type=simple`, `Restart=always`, `RestartSec=5s`, `NoNewPrivileges=yes`, `PrivateTmp=yes`):
   - **`shield` role** (`--roles shield` or `shield,canary`):
     - Capabilities: `CAP_BPF CAP_PERFMON CAP_NET_ADMIN CAP_SYS_ADMIN CAP_DAC_READ_SEARCH CAP_SYS_PTRACE`
     - `ProtectSystem=full`, `ReadWritePaths=-/run/cyberd -/var/lib/cyberd -/etc/cyberd -/sys/fs/bpf -/sys/fs/cgroup`
     - `MemoryMax=512M`, `CPUQuota=20%`
   - **Canary-only role** (`--roles canary`, honeypot mode):
     - **`CapabilityBoundingSet=` (ZERO capabilities!)**
     - `ProtectSystem=strict`, `ReadWritePaths=-/etc/cyberd -/var/lib/cyberd` + canary plant roots (`/root /home /opt /srv /data /mnt /var/backups /var/www /var/lib/jenkins`)
2. **`cyberd-watchdog.service` + `cyberd-watchdog.timer`**:
   - Fires `OnBootSec=1min`, `OnUnitActiveSec=30s`, running `/usr/local/bin/cyberd watchdog`.
   - Independently enforces the 90s dead-man rollback even if `cyberd.service` crashes mid-apply.

---

## Kubernetes install (Helm chart)

Register one parent cluster asset in the portal, mint its token, and install the public chart
(source `charts/cyberd` in `helixml/cyber`; chart version == cyberd version == image tag):

```bash
helm upgrade --install cyberd oci://ghcr.io/helixml/charts/cyberd \
  --namespace helix-cyber --create-namespace \
  --set portal.url="$CYBER_URL" \
  --set cluster.name=<cluster-asset-endpoint> \
  --set-file enrollment.token=<(printf '%s' 'she_...')
```

Key values (`helm show values oci://ghcr.io/helixml/charts/cyberd`):

| Value | Default | Notes |
|---|---|---|
| `cluster.name` | *(required)* | Cluster name nodes enroll under (`k8s://<cluster>/<node>`); the portal's command pre-fills the asset's sanitized endpoint. Install fails fast if empty. |
| `enrollment.token` / `enrollment.existingSecret` + `secretKey` | — / `enroll-token` | One is required. Use `existingSecret` with External Secrets etc. |
| `portal.url` | `https://cyber.helix.ml` | |
| `image.tag` / `image.digest` | chart `appVersion` / — | Digest pins immutably. |
| `tolerations` | `[{operator: Exists}]` | Every node, incl. control plane. |
| `nodeSelector` / `affinity` | `kubernetes.io/os: linux` / `{}` | |
| `priorityClassName` | `""` | Set `system-node-critical` where the cluster allows it outside `kube-system`. |
| `hostPaths.criSocketDir` | `/run/containerd` | k3s: `/run/k3s/containerd`; CRI-O: `/var/run/crio`. |
| `appArmorProfile` | `Unconfined` | Field on K8s ≥ 1.30, legacy annotation below. |
| `teardown.enabled` / `purge` / `timeout` | `true` / `true` / `3m` | Pre-delete hook that cleans every node on `helm uninstall` (see Clean uninstall). |
| `rbac.create`, `serviceAccount.*`, `resources`, `livenessProbe.*`, `extraEnv` | | |

### How `--cluster-enroll` works
- On first boot, if `/etc/cyberd/config.json` is missing and `/var/run/secrets/cyberd/enroll-token`
  exists, `cyberd run --cluster-enroll --k8s-cluster <cluster>` auto-enrolls the node without burning
  the cluster bootstrap token.
- The portal idempotently creates a child node asset `k8s://<cluster>/<node>` with label
  `k8s.parent_asset=<parent.id>` and mints a unique `shk_...` token per node.
- **Gotcha — the cluster token still expires 15 minutes after it was minted.** Nodes that join
  later (autoscaling, node replacement) get `401` and their pod crash-loops. Rotate the token on the
  cluster asset (`POST /api/ptaas/defence/assets/{id}/shirudo/bundle` or **Rotate enroll token**),
  then `helm upgrade cyberd oci://ghcr.io/helixml/charts/cyberd -n helix-cyber --reuse-values
  --set-file enrollment.token=<(printf '%s' 'she_...')`. The `checksum/enroll` annotation rolls the
  pods; already-enrolled nodes keep their host identity and ignore the new token.

### DaemonSet invariants the chart guarantees (do not override)
- **Image**: `ghcr.io/helixml/cyberd:latest` (`alpine:3.21` + `ca-certificates` + **`nftables`**).
- **Namespace / RBAC**: release namespace (`helix-cyber`); Secret `<release>-enroll` mounted `0400` at `/var/run/secrets/cyberd/enroll-token`; `ClusterRole` `<release>-node-reader` granting `get, list, watch` on core `pods`, `nodes`, `services`.
- **Pod networking & PIDs**:
  - `hostNetwork: true`, `dnsPolicy: ClusterFirstWithHostNet`
  - **`hostPID: false`** (intentional — reads host PIDs & netns via read-only `/host/proc` instead!)
  - `tolerations: [{operator: Exists}]`, `RollingUpdate` (`maxUnavailable: 1`)
- **SecurityContext**:
  - `privileged: false`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `appArmorProfile: {type: Unconfined}`
  - `capabilities: {drop: ["ALL"], add: ["BPF", "PERFMON", "NET_ADMIN", "SYS_ADMIN", "SYS_RESOURCE", "DAC_READ_SEARCH", "SYS_PTRACE"]}`
- **Resources**: requests `25m` CPU / `48Mi` RAM; limits `200m` CPU / `192Mi` RAM. The exec liveness probe (`cyberd status`, ~20-30MB) runs inside the same memory cgroup, so leave headroom above the daemon's RSS.
- **`GOMAXPROCS` from `limits.cpu`** (chart ≥ 0.7.4, only when a CPU limit is set): the host cgroup2 root mounted at `/sys/fs/cgroup` hides the pod's `cpu.max` from Go, so without it `GOMAXPROCS` = node core count. Hand-written manifests must set it too (`resourceFieldRef: {resource: limits.cpu, divisor: "1"}`).
- **11 required volume mounts**:
  - `/var/run/secrets/cyberd` (Secret `cyberd-enroll`, `ro`)
  - `/var/lib/cyberd`, `/etc/cyberd`, `/run/cyberd` (`hostPath` `DirectoryOrCreate`, `rw`)
  - **`/host/proc` ← host `/proc`** (`Directory`, `ro`) — required for `ResolveHostTGID`, multi-netns `SOCK_DESTROY`, and flowmap
  - `/run/containerd` ← host `/run/containerd` (`DirectoryOrCreate`, `ro`)
  - `/sys/kernel/btf`, `/sys/kernel/security` (`DirectoryOrCreate`, `ro`) — *no debugfs/tracefs needed*
  - **`/sys/fs/bpf`** (`DirectoryOrCreate`, **`mountPropagation: HostToContainer`**, `rw`) — zero-gap BPF link pinning
  - `/sys/fs/cgroup` (`Directory`, `ro`)
  - `/etc/machine-id` (`File`, `ro`)
- **CNI coexistence**: `cyberd_tc_in` returns `TC_ACT_UNSPEC` (`-1` / `TCX_NEXT`) and `nftables` only touches `table inet helix_cyberd`, so Cilium, Calico, Flannel, AWS VPC CNI, and kube-proxy continue untouched.

### Verify DaemonSet rollout
```bash
kubectl -n helix-cyber get ds,pods -o wide
kubectl -n helix-cyber exec ds/cyberd -- cyberd status
kubectl -n helix-cyber exec ds/cyberd -- cyberd selftest
kubectl auth can-i list pods --as=system:serviceaccount:helix-cyber:cyberd
```

---

## Config, state, runtime directories & environment variables

| Path | Mode | Contents |
|---|---|---|
| `/etc/cyberd/config.json` | `0600` | Portal URL, `shk_...` bearer token, roles, canary token, cluster/node ID |
| `/etc/cyberd/authority.json` | `0600` | Pinned org signing authority (ML-DSA-87 + Ed25519 pubkeys + `revoked_key_ids`) |
| `/etc/cyberd/node_ed25519.pem` | `0600` | Per-node Ed25519 private key signing heartbeats |
| `/etc/cyberd/node-labels.env` | `0600` | Operator-owned `KEY=VAL` labels (max 64 entries, 128B key/val) |
| `/etc/cyberd/traps.json` | `0600` | Canary bait file inventory (auto-imports legacy `/etc/canary-agent/traps.tsv`) |
| `/var/lib/cyberd/quarantine.jsonl` | `0600` | SHA-256 hashes of bundles rejected after failed apply/self-check/deadman |
| `/var/lib/cyberd/counters.json` | `0600` | Persisted eBPF counter checkpoint (prevents delta spikes across restarts) |
| `/run/cyberd/pending-confirm.json` | `0644` | Active 90s dead-man's switch state during policy rollout |
| `/run/cyberd/canary-watcher.lock` | — | `flock` held by live canary watcher so `cyberd canary verify` does not self-trip |
| `/sys/fs/bpf/cyberd/{programs,links,maps}` | `0700` | Pinned bpffs objects for zero-drop daemon restarts |

**Override env vars**: `CYBERD_CONFIG_DIR`, `CYBERD_STATE_DIR`, `CYBERD_RUN_DIR`, `CYBERD_UNIT_DIR`,
`CYBERD_BIN`, `CYBERD_TRAPS_PATH`, `CYBERD_BPF_PIN_ROOT`, `CYBERD_CGROUP_ROOT`,
`CYBERD_DEFAULT_CGROUP`, `CYBERD_TC_IFACE`, `CYBERD_PLANT_ROOTS`, `CYBERD_PORTAL_URL`,
`CYBERD_CLUSTER_NAME` / `CLUSTER_NAME`, `NODE_NAME`, `CYBERD_FLOW_EXPORT_INTERVAL` (connection-stream
window, `10s`..`10m`, default `60s`; ≥ 0.6.0), `CYBERD_PPROF_SOCKET` / `run --pprof-socket` (≥ 0.7.3, off by
default: Go pprof on a `0600` unix socket, never TCP, `cmdline` not served).

---

## Node labels (`/etc/cyberd/node-labels.env`)

- Format: one `KEY=VALUE` per line (`0600`, max 64 lines).
- Seeded once on enroll (or first bundle if missing); **never overwritten** after that.
- Before applying a bundle, `cyberd` checks the manifest's `node_selector` against this file and
  **refuses** bundles whose labels do not match.
- Labels are reported back in every signed heartbeat (`node_labels`); the portal's
  `shirudo.node.labels` check flags drift against the asset record.

---

## Upgrades & clean uninstall

`cyberd` **never auto-updates**. Operators upgrade manually as root. Preferred on hosts — re-run
the installer (keeps enrollment, restarts `cyberd.service`, no-op when already current):

```bash
curl --proto '=https' --tlsv1.2 -fsSL "$CYBER_URL/cyberd-install.sh" | sudo bash -s -- upgrade
```

The binary can also update itself (replaces the file only; packages stay at the old version):

```bash
sudo cyberd update --source ghcr --tag latest
# Or pin an exact SHA-256 checksum
sudo cyberd update --source portal --sha256 <expected_hex>
sudo systemctl restart cyberd
```

For Kubernetes, `helm upgrade cyberd oci://ghcr.io/helixml/charts/cyberd -n helix-cyber --reuse-values`
(optionally `--version <ver>`) and let the `RollingUpdate` (`maxUnavailable: 1`) roll across nodes — pinned BPF links under
`/sys/fs/bpf/cyberd` preserve protection with zero gap during restart.

### Clean uninstall
```bash
curl --proto '=https' --tlsv1.2 -fsSL "$CYBER_URL/cyberd-install.sh" | sudo bash -s -- uninstall [--purge]
# Kubernetes:
helm uninstall cyberd --namespace helix-cyber
```
On Kubernetes (chart ≥ 0.5.6) a `pre-delete` hook Job runs `cyberd teardown-daemonset`: it patches the
DaemonSet to `cyberd teardown --wait --purge` on every node at once (readiness =
`cyberd teardown --verify`) and waits up to `teardown.timeout` (keep it below `helm uninstall --timeout`, default 5m). The hook Job carries `.Values.tolerations` so it schedules on all-tainted clusters. Each node loses `/sys/fs/bpf/cyberd`,
`table inet helix_cyberd`, and (with `teardown.purge`) its identity in `/etc/cyberd` and
`/var/lib/cyberd`. The hook is best effort: on timeout it logs the remaining node count and uninstall
continues. `--no-hooks`, `teardown.enabled=false` or chart ≤ 0.5.5 leave enforcement on the nodes —
clean up per node with `sudo nft delete table inet helix_cyberd; sudo rm -rf /sys/fs/bpf/cyberd /etc/cyberd /var/lib/cyberd`.

The installer runs `cyberd uninstall`, removes `/sys/fs/bpf/cyberd` pins (detaching eBPF
programs) and `table inet helix_cyberd`, then removes the package or binary.
`cyberd uninstall` stops/disables `cyberd.service` and `cyberd-watchdog.timer`, removes unit files
and credentials (`config.json`, `authority.json`, `node_ed25519.pem`), and intentionally preserves
`traps.json` and planted canary bait files. To permanently withdraw a node from the portal side and
push a signed `shirudo.revoke` clear op, call `POST /api/ptaas/defence/assets/{id}/revoke`.
