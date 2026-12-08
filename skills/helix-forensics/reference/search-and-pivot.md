# Unified Forensics Search, Query Syntax & Entity Pivot

## Contents
- Unified search (`forensics_search` / `POST /forensics/search`)
- Search sources (vault + live telemetry)
- Structured query syntax
- Entity blast-radius pivot (`forensics_pivot` / `POST /forensics/pivot`)
- Index stats and rebuild (`forensics_reindex`)

All REST endpoints below are prefixed with `$CYBER_URL/api/ptaas` and require
`-H "Authorization: $CYBER_TOKEN"` (PocketBase user token — see
[rollout-and-api.md](../../helix-defence-policies/reference/rollout-and-api.md)). MCP calls go to
`POST $CYBER_URL/mcp` with the same Bearer token.

---

## Unified search (`forensics_search` / `POST /forensics/search`)

Searches across the dedicated SQLite FTS5 + trigram vault index and (when Shields is enabled on the
org) fans out concurrently to live Defence telemetry stores.

### Parameters

| Param (MCP / JSON body) | Default | Purpose |
|---|---|---|
| `q` (MCP also accepts `query`) | `""` | Free text, structured `field:value` query, `"quoted phrase"`, `OR`, `-term`/`NOT`, or RE2 regex |
| `mode` | `bm25` | `bm25` (ranked full-text + structured fields) \| `exact` (trigram exact substring/IP/hash/path) \| `regex` (RE2, max 512 chars) |
| `case_sensitive` | `false` | Case-sensitive matching for `exact` and `regex` modes |
| `sources` | all | Subset of source kinds (see table below) |
| `incident_id` | — | Scope results to one incident ID |
| `folder` | — | Evidence folder (`reports`, `logs`, `commands`, `database`, `network`, `screenshots`, `configs`, `iocs`, `other`) |
| `host` | — | Filter to one hostname |
| `ip` | — | Filter to one IP address |
| `severity` | — | `critical` \| `high` \| `medium` \| `low` \| `info` |
| `category` | — | Event or artifact category |
| `since` / `until` | — | RFC3339 timestamp or relative offset (`-1h`, `-24h`, `-7d`, `-30d`) |
| `limit` / `offset` | `50` / `0` | Pagination (`limit` max `200`) |
| `org` | active org | Operator-only org ID or slug override |

### Response shape
Returns `{total, hits[], facets, histogram[], source_errors?, took_ms}`:
- `hits[]`: each hit carries `source`, `record_id`, `incident_id`, `title`, `subtitle`, `snippet`,
  `matched_lines[]`, `host`, `ip`, `actor`, `severity`, `category`, `file_name`, `sha256`,
  `start_line`, `end_line`, `occurred_at`, `score`.
- `facets`: counts by `source`, `severity`, `host`, `incident`, `category`.
- `histogram[]`: time-bucketed hit counts.
- `source_errors`: map of `<source> -> <error>` if any live telemetry source could not be queried
  (vault hits are still returned).

### Examples

```bash
# Exact IP sweep across indexed logs + live flows + enforcement events
curl -fsS -X POST "$CYBER_URL/api/ptaas/forensics/search" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{
    "q": "185.220.101.42",
    "mode": "exact",
    "since": "-7d",
    "limit": 50
  }' | jq '{total, facets, source_errors, hits: [.hits[:5][] | {source, record_id, title, start_line, occurred_at}]}'

# Structured BM25 search inside evidence logs for SSH/curl activity excluding noise
curl -fsS -X POST "$CYBER_URL/api/ptaas/forensics/search" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{
    "q": "source:evidence_content host:prod-web-01 (\"Failed password\" OR curl) -healthcheck since:-24h",
    "mode": "bm25"
  }' | jq '.hits[] | {record_id, file_name, start_line, snippet}'
```

---

## Search sources (vault + live telemetry)

| Source key | Store | Contents |
|---|---|---|
| `evidence_content` | Vault index | Chunked text from evidence files (`.log`, `.txt`, `.json`/`.jsonl`, `.csv`, `.gz`, `.zst`) with line numbers and extracted timestamps |
| `evidence_meta` | Vault index | Evidence titles, descriptions, folders, hosts, filenames, SHA-256 hashes, notes, tags |
| `incident` | Vault index | Incident references (`INC-YYYY-NNN`), titles, summaries, root cause, impact, affected systems, attacker IPs |
| `report` | Vault index | Versioned incident markdown reports (`incident_versions`) |
| `timeline` | Vault index | Chronological forensic timeline events (`forensic_timeline_events`) |
| `ioc` | Vault index | Indicators of compromise (`forensic_iocs`) |
| `comment` | Vault index | Incident discussion comments (`incident_comments`) |
| `flows` | Live Defence (GCS Parquet) | Established `cyberd` TCP connection records (requires Shields enabled on org) |
| `enforcement_events` | Live Defence (GCS Parquet + signals) | Force Field / Shirudo blocked & simulated events (requires Shields enabled on org) |
| `signals` | Live Defence (PocketBase) | Detection signals across hosts, cloud, and GitHub CI (requires Shields enabled on org) |
| `canaries` | Live Defence (PocketBase) | Tripwire / canary trigger events (requires Shields enabled on org) |

---

## Structured query syntax

Available in `mode: "bm25"` (default):

| Construct | Example | Notes |
|---|---|---|
| Required terms (implicit AND) | `sshd root` | Both terms must match |
| Quoted phrase | `"Accepted publickey"` | Exact phrase match |
| OR alternatives | `curl OR wget OR python3` | Chained `OR` groups terms/phrases; wrap in `(...)` to scope |
| Exclusion | `-healthcheck`, `NOT staging`, `-"GET /health"` | Excludes term or phrase; negate individual terms/fields rather than `NOT (...)` |
| Inline regex literal | `/CVE-202[4-6]-[0-9]+/` | RE2 regex combined with other structured filters |
| Network filters | `ip:203.0.113.42`, `cidr:203.0.113.0/24`, `port:443`, `port:1024-65535` | IPv4/IPv6 normalized; port supports single or inclusive range |
| Entity & metadata filters | `host:web-01`, `service:nginx`, `actor:root`, `user:ubuntu`, `sha256:<hex>`, `cmdline:base64`, `path:/etc/shadow` | Comma-separated values OR within one field (e.g. `host:web-01,web-02`) |
| Scope & classification | `source:evidence_content,timeline`, `folder:logs`, `file:auth.log`, `severity:high,critical`, `status:active`, `kind:ip`, `category:egress`, `module:http_shield`, `action:blocked` | Negate any field with `-field:value` (e.g. `-severity:info`) |
| Time bounds | `since:-24h`, `after:2026-12-08T00:00:00Z`, `before:2026-12-08T06:00:00Z`, `until:-1h` | Relative (`-30m`, `-24h`, `-7d`) or RFC3339 UTC |

For deep boolean expressions (`AND`, `OR`, `NOT`, `-(...)`) directly on enforcement events with
process/K8s fields (`comm:`, `parent_comm:`, `exe:`, `pid:`, `ppid:`, `uid:`, `unit:`, `pod:`,
`workload:`, `http_host:`, `user_agent:`, `forwarded_for:`), call `defence_enforcement_events` with
`mode: "query"` (see [metrics-events-topology.md](../../helix-defence-observability/reference/metrics-events-topology.md)).

---

## Entity blast-radius pivot (`forensics_pivot` / `POST /forensics/pivot`)

Fans out across all vault sources and live Defence telemetry for a single indicator, deduplicates
hits, and returns a chronologically ascending trail.

### Parameters

| Param | Default | Purpose |
|---|---|---|
| `value` | *(required)* | Indicator value (e.g. `185.220.101.42`, `185.220.101.0/24`, `prod-web-01`, `admin@acme.com`, SHA-256 hex, `evil.example`, `xmrig`) |
| `entity_type` | `auto` | `auto` \| `ip` \| `cidr` \| `host` \| `actor` \| `hash` \| `domain` \| `process` |
| `incident_id` | — | Optional incident scope |
| `since` / `until` | `-7d` / `now` | RFC3339 or relative time window |
| `limit` | `200` | Max correlated events (max `1000`) |
| `org` | active org | Operator-only org override |

### Response shape
Returns `{entity_type, value, since, until, summary, events[], histogram[], truncated, took_ms}`:
- `summary`: `{total_events, first_seen, last_seen, by_source, related_hosts[], related_ips[], related_incidents[]}` (where `related_incidents[]` contains `{id, reference, title}`).
- `events[]`: chronologically ordered correlated events with `source`, `record_id`, `incident_id`,
  `occurred_at`, `title`, `detail`, `host`, `ip`, `actor`, `severity`.

```bash
curl -fsS -X POST "$CYBER_URL/api/ptaas/forensics/pivot" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{"value":"185.220.101.42","since":"-7d","limit":200}' \
  | jq '{entity_type, summary, first_5_events: .events[:5]}'
```

---

## Index stats and rebuild (`forensics_reindex`)

Check index readiness and document counts, or trigger an idempotent org backfill + orphan prune
(also retries any evidence files that previously hit a transient I/O error):

```bash
# Health readiness
curl -fsS "$CYBER_URL/api/ptaas/health" | jq '{ok, version, forensics_search}'

# Per-source document counts for the org
curl -fsS "$CYBER_URL/api/ptaas/forensics/search/stats" \
  -H "Authorization: $CYBER_TOKEN" | jq .

# Rebuild org index (requires operator, owner, admin, defence_operator, or engineer)
curl -fsS -X POST "$CYBER_URL/api/ptaas/forensics/reindex" \
  -H "Authorization: $CYBER_TOKEN" | jq .
```

MCP equivalent: `forensics_reindex` (optional `org` for operators).
