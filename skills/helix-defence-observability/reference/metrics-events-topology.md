# Portal Metrics, Enforcement Events, Signals & Live Topology

## Contents
- Enforcement metrics (`GET /defence/enforcement/metrics`)
- Enforcement event log & IOC exports (`GET /defence/enforcement/events`)
- Signals triage (`GET/POST /defence/signals`)
- Live service & flow topology (`GET /defence/topology`)
- Host resource metrics (`GET /defence/assets/{id}/metrics`)
- How telemetry reaches the portal (Heartbeat v3 & OTLP)

All endpoints below are prefixed with `$CYBER_URL/api/ptaas` and require `-H "Authorization: $CYBER_TOKEN"` (PocketBase user token — see [rollout-and-api.md](../../helix-defence-policies/reference/rollout-and-api.md)).

---

## Enforcement metrics (`GET /defence/enforcement/metrics`)

Backed by `defmetrics.Store` (daily JSONL compacted hourly at `:07` into zstd Parquet + 1h rollups,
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

Backed by `defevents.Store` (daily append-only JSONL compacted to zstd Parquet), merged &
deduplicated with PocketBase `defence_signals`, and enriched with GeoIP/ASN/Tor/threat-intel badges
(`External`, `Fleet`, `Private LAN`, `Cloud IMDS`, `Scanner`, `Tor exit`, `Malicious`, `Botnet`,
`Cloud VPS`, `VPN`, `Proxy`, `CDN`).

### Query parameters
| Param | Purpose |
|---|---|
| `range` | `1h` \| `6h` \| `24h` \| `7d` \| `30d` |
| `asset` | Filter by host asset ID |
| `policy` | Filter by policy ID (shows "What would be affected" in observe mode) |
| `action` | e.g., `blocked`, `simulated`, `observed` |
| `direction` | `inbound` \| `outbound` \| `host` |
| `category` | Event category (e.g., `egress_denied`, `http_denied`, `inbound_denied`, `egress_observed`) |
| `module` | Module / shield / sandbox ID |
| `src` / `dst` | Source or destination IP/CIDR |
| `q` | Free-text forensic search (paths, comms, IPs, ports) |
| `page` / `page_size` | Pagination |

### Export endpoint (`GET /defence/enforcement/events/export`)
Accepts all filter params above plus `format=csv|json|ioc`:
- `csv` / `json`: full forensic rows
- `ioc`: deduplicated threat-intel indicator bundle

```bash
# Inspect recent blocked outbound events on one host
curl -fsS "$CYBER_URL/api/ptaas/defence/enforcement/events?range=1h&asset=$ASSET_ID&direction=outbound&page=1&page_size=50" \
  -H "Authorization: $CYBER_TOKEN" | jq '.items[] | {ts, action, category, module, src, dst, detail}'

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
| `window` | `1h` | `15m` \| `1h` \| `6h` \| `24h` |
| `asset_id` (or `asset`) | all | Scope to one host or Kubernetes cluster |
| `namespace` | all | Filter to one Kubernetes namespace |
| `include_system` | `true` | Include `kube-system` / system namespaces |
| `include_control_plane` | `false` | Set `true` to reveal `cyberd` ↔ portal (`cyber.helix.ml` / `PTAAS_PUBLIC_URL`) flows |

### Key stitching invariants
- **Org-scoped network directory**: isolates RFC1918/Tailnet IPs by org and separates dedicated
  Docker/K8s pod IPs from host node NIC IPs so `hostNetwork: true` pods cannot hijack host flows.
- **24h rolling flow ledger**: up to 200 entries per host (`asset.shirudo_state["flow_ledger"]`);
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
- **`full_shirudo`**: posts OTLP HTTP/JSON (`shirudo.keepalive/1` + `kernel-obs`) to
  `POST /api/ptaas/defence/shirudo/v1/logs` with offline TPM 2.0 quote verification.
