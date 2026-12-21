# Host, Kubernetes, eBPF & nftables Diagnostics

## Contents
- `cyberd` CLI & daemon log inspection (Linux & Kubernetes)
- Inspecting eBPF programs, links, and maps (`bpftool`)
- Complete reference: all 13 `cyberd_*` eBPF programs
- Complete reference: all 19 `cyberd_*` BPF maps
- Inspecting nftables, NFLOG & observe-mode kernel logs
- Kernel capability & state file checks

---

## `cyberd` CLI & daemon log inspection (Linux & Kubernetes)

### Standalone Linux host (`systemd`)
```bash
# Overall health, authority pin, helix_cyberd nft table, ActiveHooks, AvailableFeatures, summed counters
sudo cyberd status

# Live listening services, exposures (loopback/tailnet/cluster/lan/public), and active flows
sudo cyberd flows
sudo cyberd flows --json | jq .

# Kernel feature probe + nft -c dry-run + canary trap checks
sudo cyberd selftest

# Live daemon + 30s dead-man watchdog logs
journalctl -u cyberd -u cyberd-watchdog -f
journalctl -u cyberd -u cyberd-watchdog -n 200 --no-pager | grep -iE "error|warn|rollback|quarantine|enforce|apply"
```

### Kubernetes cluster (`DaemonSet` in `helix-cyber`)
```bash
kubectl -n helix-cyber get ds,pods -o wide
kubectl -n helix-cyber logs -l app.kubernetes.io/name=cyberd --tail=200

# Run CLI diagnostics on a specific node's pod
POD=$(kubectl -n helix-cyber get pod -l app.kubernetes.io/name=cyberd -o jsonpath='{.items[0].metadata.name}')
kubectl -n helix-cyber exec "$POD" -- cyberd status
kubectl -n helix-cyber exec "$POD" -- cyberd flows --json
kubectl -n helix-cyber exec "$POD" -- cyberd selftest

# Verify RBAC for pod/service name attribution
kubectl auth can-i list pods --as=system:serviceaccount:helix-cyber:cyberd
kubectl auth can-i list services --as=system:serviceaccount:helix-cyber:cyberd
```

*Safety note:* `cyberd status`, `flows`, `watchdog`, and `rollback` attach read-only with
`PreserveSelfTGID=true` and `SkipAutoFlowMap=true`, so they never disturb the running daemon's
self-exclusion or counters.

---

## Inspecting eBPF programs, links, and maps (`bpftool`)

All `cyberd` BPF objects are pinned under `/sys/fs/bpf/cyberd/{programs,links,maps}` for zero-gap
restarts.

```bash
# Confirm /sys/fs/bpf is a real bpffs (BPF_FS_MAGIC), not tmpfs
mount | grep '/sys/fs/bpf'
ls -la /sys/fs/bpf/cyberd/{programs,links,maps}

# Loaded cyberd programs & kernel links
sudo bpftool prog list | grep -A3 cyberd_
sudo bpftool link show

# All cyberd maps
sudo bpftool map list | grep -A2 cyberd_

# Verify daemon self-exclusion TGID (must match host PID of running cyberd)
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_config

# Live per-CPU kernel enforcement counters
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_net_counters
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_tc_counters
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_http_counters
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_lsm_counters
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_sysctl_counters

# Active rules currently loaded in kernel LPM / policy maps
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_egress_v4
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_deny_v4
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_http_lpm
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_mgmt_ports
sudo bpftool map dump pinned /sys/fs/bpf/cyberd/maps/cyberd_flows | head -n 40
```

---

## Complete reference: all 15 `cyberd_*` eBPF programs

| Set | Program name(s) | Kernel hook | Purpose |
|---|---|---|---|
| `cgroup_net` | `cyberd_cg_conn4`, `cyberd_cg_conn6` | `cgroup/connect4`, `cgroup/connect6` | Outbound CIDR/port allow/deny/watch (`connect6` filters `::ffff:a.b.c.d`; native IPv6 handled by nftables) |
| `tc_ingress` | `cyberd_tc_in` | `SchedCLS` via TCX (`link.Head`, Linux >= 6.6) | Fast inbound IPv4 deny (`TC_ACT_SHOT` on enforce; `TC_ACT_UNSPEC`/`TCX_NEXT` on pass for CNI safety) |
| `lsm_sandbox` | `cyberd_lsm_sock`, `cyberd_lsm_exec`, `cyberd_lsm_open` | `lsm/socket_create`, `lsm/bprm_check_security`, `lsm/file_open` | Raw/family socket guard; symlink-proof `(cgroup_id, s_dev, i_ino)` exec & write blocking (requires `lsm=bpf`) |
| `cve_shield` | `cyberd_sysctl` (+ `cyberd_lsm_sock`) | `cgroup/sysctl` (+ `lsm/socket_create`) | Zero-reboot sysctl write blocker (`LegacyCgroupSysctl` on Linux < 5.17 omits pid/uid/comm) |
| `http_shield` | `cyberd_http_in` | `cgroup_skb/ingress` (Linux >= 5.8) | HTTP method/path LPM blocker on TCP ingress (hardcoded port 22 bypass) |
| `flow_map` | `cyberd_flw_c4`, `cyberd_flw_s4`, `cyberd_flw_ops`, `cyberd_flw_out`, `cyberd_flw_in` | `cgroup/connect4`, `cgroup/sendmsg4`, `cgroup/sock_ops`, `cgroup_skb/egress`, `cgroup_skb/ingress` | Always-on passive service/connection telemetry, bidirectional TCP/UDP byte accounting (`cyberd` ≥ 0.9.0), and passive TLS SNI + correlated DNS hostname sampling (skips loopback byte accounting, survives rollbacks) |
| `obs_watch` | `cyberd_obs_exec`, `cyberd_obs_open` | `raw_tracepoint/sched_process_exec`, `kprobe/security_file_open` | Exec telemetry (no tracefs needed) + canary & `file_watch` inode opens |

---

## Complete reference: all 23 `cyberd_*` BPF maps

| Map name | Type (max entries) | Contents |
|---|---|---|
| `cyberd_egress_v4` | `LPMTrie` (16384) | Egress CIDR/port policy rules (with per-rule `Mode`) |
| `cyberd_deny_v4` | `LPMTrie` (16384) | TCX ingress deny CIDR rules |
| `cyberd_mgmt_ports` | `Hash` (256) | Exempt management TCP ports (auto-detected `sshd`, etc.) |
| `cyberd_watched_inodes` | `Hash` (4096) | `(s_dev, i_ino)` tags: `1..N` canary traps, `0x10000+` policy `host_files` |
| `cyberd_net_counters` | `PerCPUArray` (4) | `cgroup_net` indices: allow / deny / watch / err |
| `cyberd_tc_counters` | `PerCPUArray` (2) | `tc_ingress` indices: drop / observe |
| `cyberd_tc_rate` | `PerCPUArray` (1) | Per-CPU 200ms ringbuf throttle timestamp (5/s/CPU) |
| `cyberd_config` | `Array` (1) | Global config (`self_tgid` for daemon self-exclusion) |
| `cyberd_events` | `RingBuf` (1 MiB) | Single shared ringbuf carrying all kernel events to userspace |
| `cyberd_sysctl_policy` | `Hash` (4096) | Per-cgroup & wildcard (`0`) sysctl write guard rules |
| `cyberd_sysctl_counters` | `PerCPUArray` (3) | `cve_shield` sysctl allow / deny / observe |
| `cyberd_socket_shield` | `Hash` (4096) | LSM `socket_create` family & `SOCK_RAW` rules |
| `cyberd_lsm_cgroups` | `Hash` (4096) | Per-cgroup `exec_restrict` default-deny flags |
| `cyberd_lsm_exec_inodes` | `Hash` (8192) | `(cgroup_id, s_dev, i_ino)` exec allow/deny entries |
| `cyberd_lsm_write_inodes` | `Hash` (8192) | `(cgroup_id, s_dev, i_ino)` write-deny entries |
| `cyberd_lsm_counters` | `PerCPUArray` (3) | `lsm_sandbox` allow / deny / observe |
| `cyberd_http_lpm` | `LPMTrie` (4096) | `(dst_port_be, http_prefix[46])` LPM patterns |
| `cyberd_http_counters` | `PerCPUArray` (3) | `http_shield` allow / deny / observe |
| `cyberd_flows` | `LRUHash` (or `Hash`, 16384) | Passive 24B `FlowKey` → 24B `FlowMetrics` |
| `cyberd_flw_byt` | `LRUHash` (16384) | Per-flow bidirectional byte & packet counters (`40B FlowBytesKey` → `40B FlowBytesMetrics`: `tx_bytes`, `rx_bytes`, `tx_packets`, `rx_packets`) |
| `cyberd_flw_conn` | `LRUHash` (32768) | Active TCP 4-tuple direction/canonical-port lookup populated by `cyberd_flw_ops` for `cyberd_flw_out`/`cyberd_flw_in` |
| `cyberd_flowev` | `RingBuf` (1 MiB) | Connection stream (48B TCP established events) + 568B passive hostname samples (TLS ClientHello SNI, UDP/53 DNS queries & responses) |
| `cyberd_flowev_cnt` | `PerCPUArray` (2) | Ringbuf reserve failures: slot 0 = connection-stream drops (`kernel_drops`), slot 1 = hostname sample drops (isolated from flow completeness) |

---

## Inspecting nftables, NFLOG & observe-mode kernel logs

```bash
# Exact live firewall rules and packet/byte counters (single owned table)
sudo nft list table inet helix_cyberd

# Observe-mode nftables simulated matches (prefix helix-ff-watch-in: / helix-ff-watch-out:)
sudo dmesg -T | grep 'helix-ff-watch' | tail -n 50

# Check if kernel NFLOG module is available for enforced drop telemetry (group 42)
lsmod | grep nfnetlink_log
```

If `nfnetlink_log` is absent, `cyberd` silently strips `LogGroup 42` (`ff_drop` log rule) and still
enforces plain `counter drop` rules.

---

## Kernel capability & state file checks

```bash
# Kernel version (5.8+ http_shield, 5.17+ full sysctl pid/comm, 6.6+ TCX)
uname -r

# BPF-LSM enabled? Must contain "bpf" for lsm_sandbox / LSM cve_shield
cat /sys/kernel/security/lsm

# Kernel BTF present? Required for lsm_exec, lsm_open, obs_open
ls -lh /sys/kernel/btf/vmlinux

# Dead-man's switch & quarantine state
cat /run/cyberd/pending-confirm.json 2>/dev/null || echo "no pending rollout"
cat /var/lib/cyberd/quarantine.jsonl 2>/dev/null || echo "no quarantined bundles"
cat /etc/cyberd/node-labels.env 2>/dev/null || echo "no node labels"
```
