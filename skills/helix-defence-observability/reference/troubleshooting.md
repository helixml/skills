# Troubleshooting Force Field / Shirudo & `cyberd`

## Contents
- Policy keeps rolling back or is quarantined
- `firewall` apply fails with missing `nft` in Kubernetes
- `bpffs` mount error on startup
- LSM sandbox degrades to systemd drop-in or `shield` LSM enforce fails
- Hooks read `degraded` after the protected service restarted
- Kubernetes pod names missing or daemon self-events not filtered
- `cyberd_sysctl` events show `pid=0` and empty `comm` on Linux 5.15 LTS
- Bundle skipped due to node selector mismatch
- Policy creation fails with SSH lockout validation error (400)
- Policy rollout returns 409 (canary, rollback plan, or kill switch)
- Safe delete returns 409 (`verifying` or active traps)
- Policy rejected for wrong node platform (`firewall` on Full Shirudo / `ebpf_source` on Partial eBPF)
- Offline host still shows stale policy after delete or rollback
- `cyberd` pod OOM-killed or memory grows with node core count

---

## Policy keeps rolling back or is quarantined

- **Cause**: One of the 90-second dead-man's switch `SelfCheck` gates failed (local `127.0.0.1:<sshPort>`, kubelet `127.0.0.1:10248/healthz`, `$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT`, or portal heartbeat confirmation), so `cyberd` restored the previous snapshot and added the bundle SHA-256 to `/var/lib/cyberd/quarantine.jsonl`.
- **Check**:
  ```bash
  cat /var/lib/cyberd/quarantine.jsonl
  journalctl -u cyberd -u cyberd-watchdog -n 100 --no-pager
  # Or on K8s:
  kubectl -n helix-cyber logs <pod> --tail=100
  ```
- **Fix**: Fix the policy rule that broke SSH/kubelet/apiserver/portal reachability, create a new revision (which mints a new bundle SHA-256 and higher `policy_seq`), and roll it out. For immediate local recovery on a host: `sudo cyberd rollback --force`.

---

## `firewall` apply fails with missing `nft` in Kubernetes

- **Cause**: Custom container image omitted the `nftables` package. Stock `ghcr.io/helixml/cyberd:latest` installs `nftables` (`apk add nftables`).
- **Check**: `kubectl -n helix-cyber exec <pod> -- which nft`
- **Fix**: Switch the DaemonSet image to `ghcr.io/helixml/cyberd:latest` (or install `nftables` in your image) and roll the DaemonSet.

---

## `bpffs` mount error on startup

- **Cause**: `/sys/fs/bpf` is plain `tmpfs` or container rootfs instead of a real `bpf` filesystem (`BPF_FS_MAGIC`).
- **Check**: `mount | grep '/sys/fs/bpf'` (must show `type bpf`).
- **Fix**:
  - Linux host: `sudo mount -t bpf bpffs /sys/fs/bpf` (and add to `/etc/fstab`).
  - Kubernetes DaemonSet: ensure `/sys/fs/bpf` is mounted from host with `mountPropagation: HostToContainer`.

---

## LSM sandbox degrades to systemd drop-in or `shield` LSM enforce fails

- **Cause**: Kernel does not have BPF-LSM active (`bpf` missing from `/sys/kernel/security/lsm`). `cyberd` intentionally never edits GRUB.
  - `sandbox` in `observe` degrades to `obs_watch`; in `enforce` degrades to `/etc/systemd/system/<unit>.service.d/50-cyberd.conf`.
  - `shield` with `lsm/*` hook in `enforce` refuses apply honestly instead of faking enforcement.
- **Check**:
  ```bash
  cat /sys/kernel/security/lsm        # must contain "bpf"
  ls -l /sys/kernel/btf/vmlinux       # must exist for lsm_exec / lsm_open
  ```
- **Fix**: Either use non-LSM hooks (`firewall`, `cgroup_skb/ingress` HTTP shield, `cgroup/sysctl`), or enable `lsm=...,bpf` in the host kernel boot parameters and reboot.

---

## Hooks read `degraded` after the protected service restarted

- **Cause**: Restarting a systemd unit or pod removes and recreates its cgroup, and the kernel drops every eBPF link on the old one. Until `cyberd` re-attaches, the unit is **unconfined** and its hooks read `degraded` ("link no longer attached (cgroup removed or recreated)"). `cyberd` re-attaches from its sandbox reconcile loop every 10 seconds. A planted or persisted payload that runs at startup can act inside that window.
  - **`cyberd` 0.7.4 and earlier**: only `sandbox` egress hooks were re-attached. A `shield` on `cgroup_skb/ingress` (HTTP request-path shield) stayed bound to the dead cgroup and still read `active` / `enforce` while the guarded request went through (helixml/cyber#692).
- **Check**:
  ```bash
  cyberd version        # >= 0.7.5 re-attaches every cgroup hook and reports dead links as degraded
  cyberd status         # the "counters" line carries http_blocked / http_observed
  # The per-hook state (active / observing / degraded) is the heartbeat's active_hooks list,
  # shown in the portal's hook view for the asset.
  # Prove enforcement, do not trust the label: send the request the shield denies and
  # confirm it gets no response and http_blocked in `cyberd status` increments.
  ```
- **Fix**: Wait one reconcile interval (10 s) and re-check. On `cyberd` 0.7.4 or earlier, upgrade; until then re-apply the policy after every restart of the unit it protects (an empty bundle followed by the policy re-binds the new cgroup). A hook that stays `degraded` while the cgroup exists means the re-attach is failing; read the `cyberd` log for `re-attach` errors, because the dead hook is kept and retried rather than dropped.

---

## Kubernetes pod names missing or daemon self-events not filtered

- **Cause**: Either the DaemonSet is missing the host `/proc` → `/host/proc` mount (required because `hostPID: false`), or the `cyberd` ServiceAccount lacks `get/list/watch` on `pods`/`services`/`nodes`.
- **Check**:
  ```bash
  kubectl -n helix-cyber exec <pod> -- ls /host/proc/1/status
  kubectl auth can-i list pods --as=system:serviceaccount:helix-cyber:cyberd
  kubectl -n helix-cyber exec <pod> -- bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_config
  ```
- **Fix**: Ensure the DaemonSet mounts host `/proc` at `/host/proc` (`readOnly: true`) and applies the `helix-cyberd-node-reader` `ClusterRole` + `ClusterRoleBinding`.

---

## `cyberd_sysctl` events show `pid=0` and empty `comm` on Linux 5.15 LTS

- **Cause**: Expected compatibility behavior (`LegacyCgroupSysctl`). Linux kernels `< 5.17` do not expose `bpf_get_current_pid_tgid`/`uid_gid`/`comm` to `BPF_PROG_TYPE_CGROUP_SYSCTL`, so `cyberd` automatically omits those helpers to pass the verifier.
- **Check**: `uname -r` (if `< 5.17`, this is normal).
- **Fix**: No action needed — sysctl write blocking and counting are still active. Upgrade to Linux `>= 5.17` only if you need per-event PID/comm attribution on sysctl attempts.

---

## Bundle skipped due to node selector mismatch

- **Cause**: `/etc/cyberd/node-labels.env` does not satisfy the policy's `selector` (node labels are operator-owned after initial seed and are never overwritten by later bundles).
- **Check**: `sudo cat /etc/cyberd/node-labels.env` and check the portal's `shirudo.node.labels` posture check.
- **Fix**: Update `/etc/cyberd/node-labels.env` (`0600`, `KEY=VALUE` lines) on the host to match the intended labels (or update the policy's `selector`), then wait for the next 60s poll.

---

## Policy creation fails with SSH lockout validation error (400)

- **Cause**: `inbound.deny_from` contains `0.0.0.0/0` or `::/0`; or `inbound.default: "drop"` / an `inbound.deny` rule blocks TCP/22 without an explicit SSH allow rule and opt-in flag; or `http_ports` includes `22`; or `http_deny_paths` includes `"/"`.
- **Fix**:
  - Replace `deny_from: ["0.0.0.0/0"]` with `inbound.default: "drop"` + explicit `inbound.allow` rules.
  - Add an explicit TCP/22 `allow` rule and set `"allow_restricted_ssh": true` (if restricted to specific CIDRs), or `"allow_no_ssh": true` (only if you intentionally run without SSH).
  - Never include port `22` in `http_ports` or bare `"/"` in `http_deny_paths`.

---

## Policy rollout returns 409 (canary, rollback plan, or kill switch)

- **Cause**: One of four guards triggered:
  1. `canary_asset` was specified, but that canary does not yet have `status == "verified"` for the exact `policy_revision`.
  2. Direct `POST /defence/actions` omitted `rollback_plan`.
  3. Target asset has `enforcement_mode: "observe"`, `enforcement_paused: true`, missing `enforce` consent, or empty `consent_ref`.
  4. Global kill switch (`GET /defence/enforcement`) is OFF (or non-Shirudo asset lacks split write credentials).
- **Fix**: Verify the canary first (`GET /defence/actions?asset=<canary>`), check `POST /defence/policies/{id}/preview` for per-asset eligibility reasons, and check `GET /defence/enforcement`.

---

## Safe delete returns 409 (`verifying` or active traps)

- **Cause**:
  - Deleting a policy while an action is mid-`verifying` (Phase 1 guard).
  - Deleting an asset that still has active (non-retired) Tripwire traps.
- **Fix**:
  - Wait for the `verifying` action to finish (or roll it back via `POST /defence/actions/{id}/rollback`), then retry `DELETE /defence/policies/{id}`.
  - Retire active traps before deleting an asset, or call `POST /defence/assets/{id}/revoke` to permanently withdraw credentials and push `shirudo.revoke`.

---

## Policy rejected for wrong node platform

- **Cause**:
  - `kind: "firewall"` is only supported on `partial_ebpf` (`cyberd`) hosts, never `full_shirudo`.
  - Inline `ebpf_source`, `target: "full_shirudo"`, and sandbox glob fields `deny_create`/`deny_rename`/`deny_write` require a verified `full_shirudo` node.
- **Check**: Run `POST /defence/policies/{id}/preview` and inspect `partial_ebpf_notes`.
- **Fix**: Use `sandbox` (`deny_write_paths`) or typed `shield` hooks (`cgroup_skb/ingress`, `cgroup/sysctl`, `lsm/*`) on `partial_ebpf` hosts; target `full_shirudo` nodes with a label selector for custom `.bpf.c`.

---

## Offline host still shows stale policy after delete or rollback

- **Cause**: The host missed the push while offline (`convergence: "on_reconnect"`).
- **Fix**: No manual intervention required. As soon as `cyberd` reconnects and polls `GET /defence/shirudo/v1/policy`, the portal automatically prunes any deleted/disabled policy from `applied_policies` and mints a higher `policy_seq` bundle that cleanly removes the old rules.

---

## `cyberd` pod OOM-killed or memory grows with node core count

- **Cause (fixed in 0.7.4)**: before 0.7.4, flow export's zstd encoder allocated one ~1.3MB encoder per `GOMAXPROCS`, and in a DaemonSet `GOMAXPROCS` is the node's core count (the host cgroup2 mount at `/sys/fs/cgroup` hides the pod's `cpu.max`). A 48-core node held ~63MB of idle encoders, ~140MB RSS; on 0.7.4 the same node runs at ~34MB RSS. Kills cluster on the minute the exec liveness probe runs, because the probe's ~25MB is charged to the same cgroup.
- **Check**: OOM timing and RSS, then a heap profile (needs `CYBERD_PPROF_SOCKET`, ≥ 0.7.3):
  ```bash
  journalctl -k | grep 'Killed process.*cyberd'           # on the node
  ps -o rss= -p "$(pgrep -f 'cyberd run')"
  sudo curl --unix-socket /run/cyberd/pprof.sock http://cyberd/debug/pprof/heap > heap.pb.gz
  go tool pprof -top heap.pb.gz
  ```
- **Fix**: run ≥ 0.7.4 and set `GOMAXPROCS` from `limits.cpu` (the chart does it; hand-written manifests must add it). Keep liveness `timeoutSeconds` ≥ 10: the 1s default times out under CPU throttling and restarts the pod.
