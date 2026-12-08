# Evidence Inspection, Streaming Grep & Incident Management

## Contents
- Paginated raw line reader (`forensics_read_evidence` / `GET /forensics/evidence/{id}/lines`)
- Streaming evidence grep (`forensics_grep_evidence` / `POST /forensics/evidence/{id}/grep`)
- Incidents CRUD (`incident_list`, `incident_get`, `incident_create`, `incident_update`)
- Evidence, timeline & IOC management (`forensics_evidence_list`, `forensics_timeline_*`, `forensics_ioc_*`)
- Collecting live `cyberd` snapshots into an incident

All REST endpoints below are prefixed with `$CYBER_URL/api/ptaas` and require
`-H "Authorization: $CYBER_TOKEN"`. MCP tools share the same RBAC, validation, audit trail, and
immediate search indexing.

---

## Paginated raw line reader (`forensics_read_evidence`)

Reads 1-based numbered lines from any text/log/JSON/JSONL/CSV evidence file, transparently
decompressing `.gz` and `.zst` archives. Use `around` to jump directly to a matched line returned
by `forensics_search` or `forensics_grep_evidence`.

| Param | Default | Purpose |
|---|---|---|
| `evidence_id` (path `{id}` in REST) | *(required)* | `forensic_evidence` record ID |
| `start` | `1` | 1-based starting line number |
| `count` | `200` | Lines to return (max `1000`) |
| `around` | — | Optional 1-based target line to center the window around (overrides `start`) |
| `org` | active org | Operator-only org override |

```bash
# Jump to 200 lines centered on line 4812 of a gzipped log
curl -fsS "$CYBER_URL/api/ptaas/forensics/evidence/$EVIDENCE_ID/lines?around=4812&count=200" \
  -H "Authorization: $CYBER_TOKEN" | jq '{file_name, start_line, end_line, total_lines, truncated, lines: .lines[:10]}'
```

---

## Streaming evidence grep (`forensics_grep_evidence`)

Streams line-by-line across a single evidence file (`evidence_id`) or — in MCP — every evidence
file attached to an incident (`incident_id`), returning matching lines with optional before/after
context and timestamp bounds. Transparently decompresses `.gz` and `.zst` files.

| Param | Default | Purpose |
|---|---|---|
| `evidence_id` | — | Single evidence file ID (REST path `{id}`; MCP requires `evidence_id` or `incident_id`) |
| `incident_id` | — | MCP-only: grep across every evidence file attached to this incident |
| `pattern` | *(required)* | Substring, RE2 regex, or structured query |
| `mode` | `exact` | `exact` \| `regex` \| `query` |
| `case_sensitive` | `false` | Case-sensitive matching |
| `context_before` / `context_after` | `0` | Context lines before/after each match (`0..20`) |
| `max_matches` | `200` | Cap on returned matches (max `1000`) |
| `since` / `until` | — | Optional RFC3339 or relative timestamp filter on log lines |

```bash
# Regex grep with 3 lines of context on one compressed evidence log
curl -fsS -X POST "$CYBER_URL/api/ptaas/forensics/evidence/$EVIDENCE_ID/grep" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{
    "pattern": "(curl|wget).*\\|\\s*(ba)?sh",
    "mode": "regex",
    "context_before": 3,
    "context_after": 3,
    "max_matches": 100
  }' | jq '.matches[:5]'
```

---

## Incidents CRUD

| Action | MCP tool | REST endpoint | Role |
|---|---|---|---|
| List incidents | `incident_list` | `GET /incidents?status=&severity=&q=&limit=&offset=` | All org members + operator |
| Get full incident detail | `incident_get` | `GET /incidents/{id}` | All org members + operator |
| Create incident | `incident_create` | `POST /incidents` | `operator`, `owner`, `admin`, `defence_operator`, `engineer` |
| Update incident | `incident_update` | `PATCH /incidents/{id}` | `operator`, `owner`, `admin`, `defence_operator`, `engineer` |
| Delete incident | *(REST only)* | `DELETE /incidents/{id}` | `operator`, `owner`, `admin`, `defence_operator`, `engineer` |

- **Status enum:** `open` \| `investigating` \| `contained` \| `remediated` \| `closed`
- **Severity enum:** `critical` \| `high` \| `medium` \| `low` \| `info`
- **`incident_create`** auto-generates `INC-YYYY-NNN` if `reference` is omitted.
- **`incident_update`** patches only supplied fields (`title`, `severity`, `status`, `summary`,
  `root_cause`, `impact`, `commander`, `detected_at`, `contained_at`, `resolved_at`,
  `affected_systems[]`, `linked_defence_assets[]`, `linked_org_assets[]`, `attacker_ips[]`,
  `tags[]`).
- **`incident_get`** returns the incident plus versioned markdown reports (`versions`), evidence
  metadata, timeline events, IOCs, comments, linked assets, and attacker IP GeoIP/threat-intel
  enrichment.

---

## Evidence, timeline & IOC management

### Evidence vault
- **List:** MCP `forensics_evidence_list` (`incident_id`, `folder`, `host`, `q`, `limit`, `offset`)
  or `GET /forensics/evidence`.
- **Folders:** `reports` \| `logs` \| `commands` \| `database` \| `network` \| `screenshots` \|
  `configs` \| `iocs` \| `other`.
- **Upload / download / preview (REST):** `POST /forensics/evidence` (multipart form with `file`,
  `incident`, `folder`, `title`, `source_host`, `collected_at`, `notes`, `tags`),
  `GET /forensics/evidence/{id}/download`, `GET /forensics/evidence/{id}/preview`. Uploaded
  text/JSON/CSV/`.gz`/`.zst` files are hashed (SHA-256) and chunked into the search index on write.

### Timeline events
- **List:** MCP `forensics_timeline_list` (`incident_id`, `category`, `severity`, `host`, `q`,
  `limit`) or `GET /forensics/timeline`.
- **Create (single or bulk):** MCP `forensics_timeline_add` accepts either top-level fields
  (`occurred_at` + `title` required) or a bulk `events[]` array (REST: `POST /forensics/timeline`
  and `POST /forensics/timeline/bulk`).
- Always normalize `occurred_at` / `ended_at` to RFC3339 UTC, attach `evidence_ids[]` (validated
  against the same org), and set `verified: true` only after confirming the raw log or telemetry.

### Indicators of compromise (IOCs)
- **List:** MCP `forensics_ioc_list` (`incident_id`, `kind`, `status`, `q`, `limit`) or
  `GET /forensics/iocs`.
- **Create (single or bulk):** MCP `forensics_ioc_add` accepts top-level `kind` + `value` or a bulk
  `iocs[]` array (REST: `POST /forensics/iocs` and `POST /forensics/iocs/bulk`).
- **Kinds:** `ip` \| `domain` \| `account` \| `token_fingerprint` \| `hash` \| `host` \| `url` \|
  `repo` \| `file_path` \| `other`.
- **Statuses:** `active` (default) \| `blocked` \| `revoked` \| `cleaned` \| `monitoring`.

---

## Collecting live `cyberd` snapshots into an incident

To snapshot current `cyberd` flows, enforcement events, and host metrics directly into an incident's
evidence vault (preserving them as immutable JSONL/JSON artifacts indexed for search):

```bash
curl -fsS -X POST "$CYBER_URL/api/ptaas/incidents/$INCIDENT_ID/collect-cyberd" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{"range":"24h"}' | jq .
```
