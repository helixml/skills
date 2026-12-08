---
name: helix-forensics
description: Use when investigating a security incident in Helix Cyber, searching indexed forensic evidence files or live Defence telemetry for an IP, CIDR, host, hash, domain, actor, or process, pivoting on an indicator for blast radius, grepping or reading compressed evidence logs, or creating and updating incidents, timeline events, and IOCs via REST API or MCP.
---

# Helix Cyber Forensics & Attack Investigation

Helix Cyber pairs an indexed **forensic evidence vault** (dedicated SQLite FTS5 + trigram store
indexing incidents, versioned reports, evidence metadata, decompressed `.log`/`.json`/`.jsonl`/
`.csv`/`.gz`/`.zst` file contents, timeline events, IOCs, and comments) with **live Defence
telemetry** (network flows, Force Field / Shirudo enforcement events, detection signals, and
Tripwire canary triggers). Both REST (`$CYBER_URL/api/ptaas/...`) and MCP (`POST $CYBER_URL/mcp`)
share the same operations, RBAC, and audit layer.

## Quick triage map

| You want to | MCP tool | REST endpoint |
|---|---|---|
| Search evidence vault + live Defence telemetry | `forensics_search` | `POST $CYBER_URL/api/ptaas/forensics/search` |
| Pivot on an IP, CIDR, host, actor, hash, domain, or process | `forensics_pivot` | `POST $CYBER_URL/api/ptaas/forensics/pivot` |
| Read raw lines around a matched line (plain, `.gz`, `.zst`) | `forensics_read_evidence` | `GET $CYBER_URL/api/ptaas/forensics/evidence/{id}/lines?around=<n>` |
| Stream-grep one evidence file or all files on an incident | `forensics_grep_evidence` | `POST $CYBER_URL/api/ptaas/forensics/evidence/{id}/grep` |
| Multi-IP / CIDR network flow sweep across `cyberd` hosts | `defence_flows` | `GET $CYBER_URL/api/ptaas/defence/flows?ips=...&group=src` |
| Boolean / regex / CIDR enforcement event search (up to 30d) | `defence_enforcement_events` | `GET $CYBER_URL/api/ptaas/defence/enforcement/events?mode=query&q=...` |
| List detection signals or Tripwire canary triggers | `defence_signals` / `defence_canaries` | `GET $CYBER_URL/api/ptaas/defence/signals` |
| List, inspect, create, or update incidents | `incident_list` / `incident_get` / `incident_create` / `incident_update` | `GET\|POST $CYBER_URL/api/ptaas/incidents`, `GET\|PATCH .../incidents/{id}` |
| List evidence metadata; list or bulk-add timeline / IOCs | `forensics_evidence_list`, `forensics_timeline_list\|add`, `forensics_ioc_list\|add` | `GET\|POST $CYBER_URL/api/ptaas/forensics/{evidence,timeline,iocs}` |
| Check index health or rebuild an org's search index | `forensics_reindex` | `GET .../forensics/search/stats`, `POST .../forensics/reindex` |

## Start here

| You want to | Read |
|---|---|
| Run unified searches (`bm25`/`exact`/`regex`), use structured query syntax, pivot for blast radius, or rebuild the index | [reference/search-and-pivot.md](reference/search-and-pivot.md) |
| Read or stream-grep raw/compressed evidence logs, manage incidents, and write verified timeline events or IOCs | [reference/evidence-and-incidents.md](reference/evidence-and-incidents.md) |
| Query enforcement metrics, live topology, host resources, or inspect `cyberd` / eBPF / nftables directly | [helix-defence-observability](../helix-defence-observability/SKILL.md) |
| Deploy, promote, or roll back Force Field / Shirudo containment policies and response rules | [helix-defence-policies](../helix-defence-policies/SKILL.md) |

## Rules that bite

1. **Pick the right search mode.** Use `bm25` (default) for keywords, phrases, and structured
   `field:value` filters; switch to `exact` for IPs, SHA-256 hashes, file paths, and literal
   substrings (backed by the trigram index); use `regex` for RE2 patterns (capped at 512 chars).
2. **Always check `source_errors` before reading zero hits as clean.** `forensics_search` fans out
   to live Defence telemetry (`flows`, `enforcement_events`, `signals`, `canaries`) only when
   Shields is enabled on the org. Partial telemetry failures return vault results alongside
   `source_errors` rather than failing the request.
3. **Verify raw lines before citing a snippet.** Search hits on `evidence_content` include
   `record_id` (`evidence_id`) and matched line numbers — jump straight into the artifact with
   `forensics_read_evidence(evidence_id=..., around=<line>)` (transparently decompresses `.gz` and
   `.zst` logs) before writing a timeline event or report claim.
4. **Structured `OR` is for search terms/phrases, not cross-field filters.** In `forensics_search`,
   use comma-separated values for multiple values of one field (`severity:high,critical`,
   `source:evidence_content,timeline`) and `OR` between terms or quoted phrases. Full boolean
   `AND`/`OR`/`NOT` and `-(...)` groups are supported on `defence_enforcement_events` (`mode=query`).
5. **Read vs write roles.** Every org member (including `viewer`) can search, pivot, read/grep
   evidence, and list incidents/timeline/IOCs. Mutations (`incident_create`, `incident_update`,
   `forensics_timeline_add`, `forensics_ioc_add`, `forensics_reindex`) require `operator`, `owner`,
   `admin`, `defence_operator`, or `engineer`.
6. **Operators default to their active org.** Pass `org` (id or slug) on MCP tools or `?org=` on
   REST routes to target a specific customer org when acting as an operator.
7. **Verify backend readiness on `/api/ptaas/health`.** `"forensics_search": "ready"` confirms the
   dedicated index store is open. Mutations index and purge live; run `forensics_reindex` only if
   backfilling or recovering after a transient storage failure.
