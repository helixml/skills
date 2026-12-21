# Portal Metrics, Enforcement Events, Signals & Live Topology

## Contents
- Storage: where Defence telemetry lives
- Inbound connection sources (`GET /defence/flows`)
- Enforcement metrics (`GET /defence/enforcement/metrics`)
- Enforcement event log & IOC exports (`GET /defence/enforcement/events`)
- Signals triage (`GET/POST /defence/signals`)
- Live service & flow topology (`GET /defence/topology`)
- Host resource metrics (`GET /defence/assets/{id}/metrics`)
- How telemetry reaches the portal (Heartbeat v3 & OTLP)

All endpoints below are prefixed with `$CYBER_URL/api/ptaas` and require `-H "Authorization: $CYBER_TOKEN"` (PocketBase user token — see [rollout-and-api.md](../../helix-defence-policies/reference/rollout-and-api.md)).

---

## Storage: where Defence telemetry lives

All Defence telemetry (connection flows, enforcement events, enforcement metrics, host metrics) is
kept as Zstd Parquet objects in GCS (`PTAAS_DEFENCE_BUCKET`, falling back to the artifacts bucket),
never on the portal's disk. Each store buffers rows in memory and writes a part object every
`PTAAS_DEFENCE_FLUSH_INTERVAL` (2m) and at graceful shutdown; closed days are compacted into one
`<prefix>/<org|_>/<asset>/<YYYY-MM-DD>.parquet` object; retention deletes whole days.

| Store (`store` label) | Prefix | Retention |
|---|---|---|
| `flows` | `defence-flows/` | `PTAAS_FLOW_RECORD_RETENTION` (168h) |
| `events` | `defence-events/` | `PTAAS_DEFENCE_METRICS_KEEP_DAYS` (90) |
| `enforcement_metrics` | `defence-enforcement-metrics/` (+ `<day>.1h.parquet` rollups) | `PTAAS_DEFENCE_METRICS_KEEP_DAYS` (90) |
| `host_metrics` | `defence-host-metrics/` (+ rollups) | `PTAAS_DEFENCE_METRICS_KEEP_DAYS` (90) |

Prometheus (`/api/ptaas/metrics`, job `cyber-ptaas`; per API slot, reset each deploy — use
`rate`/`increase`): `ptaas_objstore_requests_total{store,op,result}`, `ptaas_objstore_bytes_total{store,op}`,
`ptaas_objstore_request_duration_seconds`, `ptaas_objstore_stored_bytes{store}`, `ptaas_objstore_objects{store}`,
`ptaas_objstore_buffered_rows{store}`, `ptaas_objstore_dropped_rows_total{store}` (telemetry lost — paged),
`ptaas_defence_flow_records_ingested_total`, `ptaas_defence_flow_batches_rejected_total{reason}`.

## Inbound & outbound connection flows (`GET /defence/flows`)

Every established TCP connection (`cyberd` ≥ 0.6.0) and bidirectional TCP/UDP byte & packet volume
plus passive destination hostname (`cyberd` ≥ 0.9.0), IPv4 and IPv6, aggregated per 60s window
per `(direction, proto, src, dst, dst_port)`. Unlike topology's top-N ledger, nothing is ranked away.
Each row carries `tx_bytes`, `rx_bytes`, `bytes`, `tx_packets`, `rx_packets`, `dst_public`,
`dst_domain`, and `dst_domain_verified` (`true` only when correlated DNS answer agrees with the IP
and any observed TLS SNI; SNI-only domains are advisory and never satisfy egress alert allowlists).

| Param | Default | Purpose |
|---|---|---|
| `asset` | all | One host |
| `direction` | all | `ingress` \| `egress` |
| `public` | off | `1` = only globally routable source IPs |
| `dst_public` | off | `1` = only globally routable destination IPs |
| `src_ip` / `dst_ip` / `ip` | — | Exact source, destination, or either-side IP |
| `src_cidr` / `dst_cidr` / `cidr` | — | CIDR prefix on source, destination, or either side (e.g. `203.0.113.0/24`) |
| `dst_domain` / `dst_domain_contains` | — | Exact or wildcard (`*.example.com`) / substring destination hostname match |
| `ips` | — | Multi-IP IOC sweep (comma-separated in REST, JSON array in MCP `defence_flows`; max 100) |
| `service` / `service_id` / `service_contains` | — | Exact service name/ID or case-insensitive substring match |
| `dst_port` (or `port`) / `dst_ports` | — | Exact destination port or comma-separated / array port list (`1..65535`) |
| `since` / `until` | last 24h | RFC3339 |
| `group` | `none` | `none` \| `src` \| `dst` \| `domain` \| `port` \| `service` \| `pair` \| `bucket` |
| `sort` | `connections` | `connections` \| `bytes` \| `tx_bytes` \| `rx_bytes` \| `last_seen` |
| `limit` | 200 | max 1000; `truncated` says when it cut |

```bash
curl -fsS "$CYBER_URL/api/ptaas/defence/flows?asset=$ASSET_ID&direction=ingress&group=src&public=1&since=$(date -u -d '-7 days' +%FT%TZ)" \
  -H "Authorization: $CYBER_TOKEN" | jq '.items[:20]'
```

The same is the MCP tool `defence_flows` and the "Inbound sources" tab on a Defence host.

## Enforcement metrics (`GET /defence/enforcement/metrics`)

Backed by `defmetrics.Store` on GCS (see Storage above: parts, daily compaction + 1h rollups,
retained `PTAAS_DEFENCE_METRICS_KEEP_DAYS`, default 90 days).

### Query parameters
| Param | Values | Notes |
|---|---|---|
| `range` | `1h` (2m step), `6h` (15m), `24h` (1h), `7d` (6h), `30d` (24h) | `<= 24h` reads raw points; `> 24h` reads 1h rollups |
| `asset` | asset ID (optional) | Scope to a single host/node |
| `policy` | policy ID (optional) | Enables strict per-policy metric isolation |

### Metric series recorded
- `enforce.blocked.calls` / `enforce.blocked.bytes` — enforced drops (eBPF + nftables)
- `enforce.watched.calls` / `enforce.watched.bytes` — observe-mode simulated hits & IP watches
- `enforce.file.events` — kernel file-open watches (`obs_watch` / `watch` policies)
- `enforce.tamper.events` — integrity / tamper alerts
- `enforce.active_controls` — active enforcement control count per host
- `enforce.policy.blocked` / `enforce.policy.simulated` — **per-policy labeled counters** preferred whenever `policy=<id>` is passed, preventing cross-attribution between multiple shields/sandboxes on the same host
- `topology.flow.connections` — flow volume counter

### Example
```bash
# Check simulated vs blocked impact for one policy over the last 6h
curl -fsS "$CYBER_URL/api/ptaas/defence/enforcement/metrics?policy=$POLICY_ID&range=6h" \
  -H "Authorization: $CYBER_TOKEN" | jq '{totals, by_module, by_host, correlations}'
```

---

## Enforcement event log & IOC exports (`GET /defence/enforcement/events`)

Backed by `defevents.Store` (Parquet objects on GCS with per-row-group split-block Bloom filters on
`src`, `dst`, `http_host`, `comm`, `module`, `category`, `service`, `pod`, `workload`), merged &
deduplicated with PocketBase `defence_signals`, and enriched with GeoIP/ASN/Tor/threat-intel badges
(`External`, `Fleet`, `Private LAN`, `Cloud IMDS`, `Scanner`, `Tor exit`, `Malicious`, `Botnet`,
`Cloud VPS`, `VPN`, `Proxy`, `CDN`). Also exposed via MCP `defence_enforcement_events` (which
accepts `search` + optional RFC3339 `from`/`to` in addition to `range`).

### Query parameters
| Param | Purpose |
|---|---|
| `range` | `1h` \| `6h` \| `24h` \| `7d` \| `30d` |
| `asset` | Filter by host asset ID |
| `policy` | Filter by policy ID (shows "What would be affected" in observe mode) |
| `action` | `blocked` \| `simulated` \| `all` |
| `direction` | `inbound` \| `outbound` \| `host` |
| `category` | Event category (e.g., `egress_denied`, `http_denied`, `rate_limited`, `inbound_denied`, `egress_observed`, `rate_limit_observed`) |
| `module` | Module / shield / sandbox ID |
| `src` / `dst` | Source or destination IP/hostname/domain filter |
| `ips` | Multi-IP batch filter matching `src`, `dst`, or `forwarded_for` (comma-separated in REST, array in MCP) |
| `cidr` | CIDR prefix matching `src`, `dst`, or `forwarded_for` |
| `mode` | `substring` (default) \| `regex` (RE2) \| `query` (structured boolean `AND`/`OR`/`NOT`, `-(...)`, field filters: `src:`, `dst:`, `ip:`, `dport:`, `sport:`, `comm:`, `parent_comm:`, `cmdline:`, `exe:`, `path:`, `http_host:`, `user_agent:`, `forwarded_for:`, `pid:`, `ppid:`, `uid:`, `unit:`, `pod:`, `workload:`, `service:`, `module:`, `category:`, `action:`, `direction:`) |
| `q` (`search` in MCP) | Search query string interpreted per `mode` |
| `page` / `page_size` | Pagination (`page_size` max 200) |

### Export endpoint (`GET /defence/enforcement/events/export`)
Accepts all filter params above (including `ips`, `cidr`, `mode`, `q`) plus `format=csv|json|ioc`:
- `csv` / `json`: full forensic rows
- `ioc`: deduplicated threat-intel indicator bundle

```bash
# Structured boolean query across blocked outbound events on one host
curl -fsSG "$CYBER_URL/api/ptaas/defence/enforcement/events" \
  -H "Authorization: $CYBER_TOKEN" \
  --data-urlencode "range=24h" \
  --data-urlencode "asset=$ASSET_ID" \
  --data-urlencode "mode=query" \
  --data-urlencode "q=action:blocked (comm:curl OR cmdline:base64) -dst:10.0.0.0/8" \
  | jq '.items[] | {ts, action, category, module, src, dst, comm, detail}'

# Export deduplicated IOCs from the last 24h
curl -fsS "$CYBER_URL/api/ptaas/defence/enforcement/events/export?range=24h&format=ioc" \
  -H "Authorization: $CYBER_TOKEN" -o iocs-24h.json
```

---

## Signals triage (`GET/POST /defence/signals`)

Enforcement alerts, tamper events, and GitHub CI signals (`gha.*`) land in `defence_signals` with
severity `critical|high|medium|low|info` and state `open|expected|incident`.

```bash
# List untriaged (open) signals
curl -fsS "$CYBER_URL/api/ptaas/defence/signals?state=open" \
  -H "Authorization: $CYBER_TOKEN" | jq '.items[] | {id, severity, kind, title, asset}'

# Triage a signal as expected or incident
curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/signals/$SIGNAL_ID/triage" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{"state":"expected","note":"authorized scheduled backup"}' | jq .
```

---

## Live service & flow topology (`GET /defence/topology`)

Stitches eBPF `flow_map` streams + `/proc/net` snapshots across all enrolled `cyberd` hosts and
Kubernetes clusters into a unified service graph with shield posture overlays (`enforced` |
`observe` | `unshielded`) and attack-pattern correlations.

### Query parameters
| Param | Default | Purpose |
|---|---|---|
| `window` | `1h` | `15m` \| `1h` \| `6h` \| `24h` \| `7d` |
| `asset_id` (or `asset`) | all | Scope to one host or Kubernetes cluster |
| `namespace` | all | Filter to one Kubernetes namespace |
| `include_system` | `true` | Include `kube-system` / system namespaces |
| `include_control_plane` | `false` | Set `true` to reveal `cyberd` ↔ portal (`cyber.helix.ml` / `PTAAS_PUBLIC_URL`) flows |

### Key stitching invariants
- **Org-scoped network directory**: isolates RFC1918/Tailnet IPs by org and separates dedicated
  Docker/K8s pod IPs from host node NIC IPs so `hostNetwork: true` pods cannot hijack host flows.
- **Rolling flow ledger**: `PTAAS_FLOW_LEDGER_RETENTION` (24h) / `PTAAS_FLOW_LEDGER_MAX_ENTRIES` (200) per host (`asset.shirudo_state["flow_ledger"]`, a top-N view — use `/defence/flows` for every source);
  synthesizes blocked/simulated edges from recent `defence_signals` even if a connection never completed.
- **Canvas layouts**: saved per `(org, scope_key)` via `GET/PUT/DELETE /api/ptaas/defence/topology/layout`.

```bash
curl -fsS "$CYBER_URL/api/ptaas/defence/topology?window=1h&include_control_plane=false" \
  -H "Authorization: $CYBER_TOKEN" | jq '{
    services: (.services | length),
    nodes: (.nodes | length),
    edges: (.edges | length),
    blocked_edges: [.edges[] | select(.verdict == "blocked" or .verdict == "simulated")]
  }'
```

---

## Host resource metrics (`GET /defence/assets/{id}/metrics`)

For SSH-monitored assets, the backend samples CPU, memory, disk, network, top CPU processes (2s
`/proc/<pid>/stat` delta), and NVIDIA GPU utilisation (`nvidia-smi`) every 5 minutes
(`PTAAS_DEFENCE_METRICS_CRON`).

```bash
curl -fsS "$CYBER_URL/api/ptaas/defence/assets/$ASSET_ID/metrics?range=24h" \
  -H "Authorization: $CYBER_TOKEN" | jq '{summary, top_processes, gpu_processes}'
```

---

## How telemetry reaches the portal (Heartbeat v3 & OTLP)

- **`partial_ebpf` (`cyberd`)**: posts Ed25519-signed `force-field-heartbeat/3` every ~60s to
  `POST /api/ptaas/defence/shirudo/v1/heartbeat` (512 KiB body cap, `extensions_json` max 384 KiB).
  Enforces strictly monotonic `seq`, ±10m clock skew, and matching `enrollment_generation`. Carries:
  - `report` (up to 256 per-control states)
  - `events` (up to 200 forensic events, eBPF ringbuf + NFLOG group 42)
  - `counters` (up to 256 delta counters; checkpointed in `/var/lib/cyberd/counters.json`)
  - `active_hooks` (up to 128 kernel `prog_id`/`prog_tag` records)
  - `available_features`, `confirm_policy_seq` / `rolled_back_seq` / `rollback_reason`
  - `service_map` (capped at 64 local IPs, 128 services, 180 flows, 128 K8s services; trimmed automatically to fit below 512 KiB)
  - `node_labels`
- **Connection stream (`cyberd` ≥ 0.6.0)**: separate from the heartbeat. `cyberd_flw_ops` emits one
  ringbuf event (`cyberd_flowev`) per established TCP connection; `cyberd` aggregates per
  `CYBERD_FLOW_EXPORT_INTERVAL` (60s) and posts zstd JSON to `POST /api/ptaas/defence/shirudo/v1/flows`
  with headers `X-Cyberd-Node`, `X-Cyberd-Timestamp`, `X-Cyberd-Batch`, `X-Cyberd-Signature` (Ed25519
  over `cyberd-flows/1|asset|node|batch|ts|sha256(body)`). Retries keep the batch id (duplicate = no-op);
  rejections are counted in `ptaas_defence_flow_batches_rejected_total{reason}`.
- **`full_shirudo`**: posts OTLP HTTP/JSON (`shirudo.keepalive/1` + `kernel-obs`) to
  `POST /api/ptaas/defence/shirudo/v1/logs` with offline TPM 2.0 quote verification.
