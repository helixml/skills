---
name: helix-defence-observability
description: Use when querying Helix Cyber Defence enforcement metrics, blocked or simulated event logs, IOC exports, live service topology, inbound connection sources (who connected to a host), or host resource metrics; when inspecting `cyberd` eBPF programs, maps, or nftables state on a Linux host or Kubernetes node; or when debugging policy rollbacks, quarantined bundles, missing pod attribution, or degraded hooks.
---

# Helix Defence Observability, Metrics, Logs & Diagnostics

Observability for Force Field / Shirudo spans **three layers**. Check them in this order depending
on whether you are validating policy impact (start at Layer 1) or debugging a broken host/hook
(go straight to Layers 2 & 3):

1. **Portal telemetry (REST API / UI)** — every established connection per host (the `cyberd`
   connection stream: source IPs, IPv4 + IPv6), Parquet enforcement counter time series, paginated
   blocked/simulated event logs with GeoIP/threat-intel enrichment, CSV/JSON/IOC exports,
   `defence_signals`, cross-node service topology, and host CPU/mem/GPU metrics.
2. **`cyberd` daemon on the host or K8s node** — `cyberd status`, `cyberd flows`, `cyberd selftest`,
   `journalctl` / `kubectl logs`, and `/var/lib/cyberd/quarantine.jsonl`.
3. **Linux kernel ground truth** — `bpftool prog|link|map` (pinned under `/sys/fs/bpf/cyberd`),
   `nft list table inet helix_cyberd`, `dmesg` observe-mode watch logs, and `/sys/kernel/security/lsm`.

## Quick triage map

| You want to check | Command or endpoint |
|---|---|
| Did my policy block or simulate traffic? | `GET $CYBER_URL/api/ptaas/defence/enforcement/metrics?policy=<id>&range=1h` |
| Exact blocked/simulated connections, HTTP paths, or structured query (`mode=query\|regex`) | `GET $CYBER_URL/api/ptaas/defence/enforcement/events?policy=<id>&range=1h&mode=query&q=...` (MCP `defence_enforcement_events`) |
| Download CSV / JSON / deduplicated IOCs | `GET $CYBER_URL/api/ptaas/defence/enforcement/events/export?range=24h&format=ioc` |
| Who connected to a host, or multi-IP / CIDR / port sweep | `GET $CYBER_URL/api/ptaas/defence/flows?asset=<id>&direction=ingress&group=src&public=1` (MCP `defence_flows`) |
| Live cross-node service & connection graph | `GET $CYBER_URL/api/ptaas/defence/topology?window=1h` |
| Host CPU / RAM / Disk / GPU / busiest processes | `GET $CYBER_URL/api/ptaas/defence/assets/{id}/metrics?range=24h` |
| Is `cyberd` healthy and which hooks are active? | `sudo cyberd status` (or `kubectl -n helix-cyber exec <pod> -- cyberd status`) |
| Live flows directly from the node | `sudo cyberd flows --json` |
| Why did a policy roll back? | `cat /var/lib/cyberd/quarantine.jsonl` + `journalctl -u cyberd -u cyberd-watchdog -n 100` |
| Exact active nftables rules & packet counters | `sudo nft list table inet helix_cyberd` |
| Loaded eBPF programs, links, and live counters | `sudo bpftool prog list \| grep -A3 cyberd_` + `bpftool map dump pinned /sys/fs/bpf/cyberd/maps/...` |

## Start here

| You want to | Read |
|---|---|
| Query enforcement metrics, event logs, IOC exports, signals, topology, or host resources via API | [reference/metrics-events-topology.md](reference/metrics-events-topology.md) |
| Inspect `cyberd`, `bpftool` (all 13 programs & 21 maps), `nftables`, NFLOG, and kernel capabilities | [reference/host-ebpf-diagnostics.md](reference/host-ebpf-diagnostics.md) |
| Match a symptom (rollback, quarantine, missing `nft`, `lsm=bpf`, 5.15 pid=0, 409 errors) to a fix | [reference/troubleshooting.md](reference/troubleshooting.md) |
| Search across forensic evidence vault + live telemetry, pivot on indicators, or manage incidents | [helix-forensics](../helix-forensics/SKILL.md) |
| Change, promote, roll back, or delete policies | [helix-defence-policies](../helix-defence-policies/SKILL.md) |
| Install, configure, or upgrade `cyberd` / K8s DaemonSet | [helix-cyberd-deploy](../helix-cyberd-deploy/SKILL.md) |

## Rules that bite

1. **Parquet resolution switches at 24h.** Ranges `1h`, `6h`, `24h` query raw points (steps `2m`, `15m`, `1h`); `7d` and `30d` query 1-hour rollups (steps `6h`, `24h`). Hourly compaction runs at minute `:07`.
2. **Always filter by `policy=<id>` when verifying a single policy.** The metrics backend isolates per-policy `enforce.policy.blocked` / `enforce.policy.simulated` counters so traffic blocked by other shields on the same host does not pollute your check.
3. **Topology hides control-plane traffic by default.** Flows to `cyber.helix.ml`, `PTAAS_PUBLIC_URL`, and `cyberd` → `*.helix.ml` are suppressed unless you pass `include_control_plane=true`.
4. **Oneshot CLI commands are safe while `cyberd` is running.** `cyberd status`, `flows`, `watchdog`, and `rollback` attach with `PreserveSelfTGID=true` so they never overwrite the live daemon's `self_tgid` in `cyberd_config[0]`.
5. **Passive `flow_map` survives rollbacks.** Even after a dead-man rollback or `cyberd rollback --force`, `cyberd_flows` stays attached so you keep visibility while debugging.
6. **`cyberd_sysctl` emitting `pid=0, comm=""` on Linux 5.15 LTS is normal.** `LegacyCgroupSysctl` mode runs automatically on kernels `< 5.17` to pass the verifier; sysctl writes are still blocked/logged.
7. **Inbound sources come from the connection stream, not the topology.** Topology's flow ledger keeps a bounded top-N per host and drops one-off connections; `GET /defence/flows` holds every connection `cyberd` ≥ 0.6.0 saw, per 60s window, kept `PTAAS_FLOW_RECORD_RETENTION` (7d default). A host behind a proxy or load balancer only sees that proxy's address unless the proxy preserves the client IP.
8. **Defence telemetry lives only in GCS.** Flows, enforcement events, enforcement and host metrics are Parquet objects in `PTAAS_DEFENCE_BUCKET`; nothing is on the portal's disk. The newest ~2 minutes are in portal memory (readable, not yet in the bucket). Watch `ptaas_objstore_*` (Grafana "PTaaS Defence Storage (prod)").
9. **Always use `--force` for manual rollback.** `cyberd help` prints `[--recover]`, but the real flag is `sudo cyberd rollback --force`.
