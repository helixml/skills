# Policy Lifecycle, REST API, and MCP Tool Reference

## Contents
- Authentication (REST and MCP)
- Targeting hierarchy & reserved selector keys
- Complete rollout, approval, verification, rollback & safe-delete workflow
- Global kill switch & non-Shirudo split credentials
- REST API endpoints & curl examples
- MCP tool reference (`POST /mcp`)

---

## Authentication (REST and MCP)

The Defence REST API (`/api/ptaas/defence/...`) and MCP server (`POST /mcp`, legacy alias
`/api/ptaas/mcp`) use a **PocketBase user token**, **NOT** `HELIX_API_KEY`:

```bash
export CYBER_URL=https://cyber.helix.ml
export CYBER_TOKEN=$(curl -fsS "$CYBER_URL/api/collections/users/auth-with-password" \
  -H 'content-type: application/json' \
  -d '{"identity":"operator@example.com","password":"..."}' | jq -r .token)
```

- Pass `-H "Authorization: $CYBER_TOKEN"` on every REST and MCP request.
- Password-issued tokens expire after **12 hours**; refresh with
  `POST $CYBER_URL/api/collections/users/auth-refresh`.
- **RBAC**: creating/editing/rolling out/approving/deleting policies requires org role `owner`,
  `admin`, or `operator`.

---

## Targeting hierarchy & reserved selector keys

You target hosts at two levels: **which nodes receive the bundle** (`selector` or rollout
`asset_ids`) and **which processes/pods inside the node are matched** (workload fields inside
`spec`).

| Selector form | Example | Behavior |
|---|---|---|
| Fleet-wide | `"selector": {}` | Matches all non-revoked assets of that provider in the org |
| Node labels | `"selector": {"env":["prod"],"tier":["edge"]}` | Matches `asset.shirudo_labels` AND host `/etc/cyberd/node-labels.env` |
| Reserved portal keys | `"selector": {"asset_ids":["ast_..."]}` or `asset_id`, `node_id`, `node_ids`, `endpoint` | Evaluated by the portal (`assetMatchesPolicySelector`) and **stripped** before generating OCI `selector.toml` |
| Explicit rollout list | `POST /policies/{id}/rollout` with `{"asset_ids":["ast_1"]}` | Overrides selector for that rollout only |

---

## Complete rollout, approval, verification, rollback & safe-delete workflow

### 1. Create & update (immutable revisions — never mutates hosts)
- `POST /api/ptaas/defence/policies` creates revision 1 (`enabled: true`, `active_revision: 1`).
- `PATCH /api/ptaas/defence/policies/{id}` re-compiles and appends immutable revision `N+1`.
- Neither call touches any live host.

### 2. Preview (dry-run before every rollout)
- `POST /api/ptaas/defence/policies/{id}/preview` compiles the latest revision, lists matched
  assets + eligibility + current sync state (`Live · rev N` / `Outdated` / `Not yet applied`), and
  surfaces `partial_ebpf_notes` (anything a stock Linux node cannot enforce).

### 3. Propose & approve rollout (canary-first)
- **Asset eligibility**: asset must not be `revoked`, `enforcement_paused` must be `false`,
  `enforcement_mode` must be `propose` or `canary_auto` (not `observe`), `consents` must include
  `enforce` or `remediate`, and `consent_ref` must be non-empty. *(Shirudo assets default on
  creation to `enforcement_mode: "propose"`, `consents: ["inspect","enforce"]`,
  `consent_ref: "shirudo-active-enforcement"`.)*
- **Canary guard**: if `canary_asset` is specified and `!= target asset`, the canary asset MUST
  already have an action with `status == "verified"` for that exact `policy_revision` — otherwise
  the API returns HTTP `409`.
- **Approval expiry**: `pending_approval` actions expire after **24 hours**.
- **Action status progression**:
  `pending_approval` → `queued` → `applied` / `canary_applied` → `verified` (or `failed` / `rolled_back`).
- **Verification**: an action becomes `verified` automatically when the node's signed heartbeat
  (`POST /defence/shirudo/v1/heartbeat`) confirms `apply_status == "applied"`, no missing BPF-LSM,
  matching `confirm_policy_seq`, and converged `active_hooks` + control report.

### 4. Mode switching (`observe` ↔ `enforce`)
- `POST /api/ptaas/defence/policies/{id}/mode` with `{"mode":"enforce","propose_rollout":true}`.
- Supported for `firewall`, `sandbox`, `shield` (rejected for `watch`).
- Creates a new revision and, when `propose_rollout: true`, automatically creates
  `pending_approval` actions for every active eligible asset where the policy is currently applied.
- Legacy `watch_to`-only firewalls auto-promote `watch_to` → `deny_to` when switched to `enforce`.

### 5. Emergency rollback (works even when paused or kill switch is OFF)
- `POST /api/ptaas/defence/actions/{id}/rollback` with `{"reason":"..."}`.
- Restores `previous_applied_policies` / `previous_tree`, pushes a signed delete OCI op if needed,
  and bumps `policy_seq`. Explicitly permitted even if `enforcement_paused: true` or the global
  kill switch is OFF.

### 6. Five-phase safe delete (`DELETE /api/ptaas/defence/policies/{id}`)
1. **`inspect`**: refuses with HTTP `409` if any action for this policy is currently `verifying`; sets `enabled = false`.
2. **`cancel_pending`**: rejects all `pending_approval` actions.
3. **`unapply_targets`**: scrubs `applied_policies[policyID]` from every asset, invalidates cached bundle hash, pushes signed `delete` op, marks active actions `rolled_back`.
4. **`verify_clean`**: re-queries DB confirming zero assets still reference the policy and zero pending/active/verifying actions remain (HTTP `409` if anything leaked).
5. **`delete_db`**: deletes policy + revisions and writes audit log.
- **Offline hosts self-heal**: when an offline host reconnects and polls
  `GET /defence/shirudo/v1/policy`, the backend prunes any deleted/disabled policy from
  `applied_policies` and mints a higher `policy_seq` bundle.

---

## Global kill switch & non-Shirudo split credentials

- **Global kill switch** (`GET/PUT /api/ptaas/defence/enforcement`, body `{"enabled":true|false,"reason":"..."}`):
  - **Host agents (`shirudo`)** default **ON** (`shirudo_effective_enabled: true`) unless an operator explicitly toggles the kill switch OFF.
  - **Cloud / SSH / CI** (`github.actions_policy`, `gcp.firewall_guardrail`, `aws.sg_guardrail`, `ssh.nft_policy`, `ssh.sshd_policy`) default **OFF** (read-only) until explicitly enabled.
- **Per-asset pause**: `PATCH /api/ptaas/defence/assets/{id}` with `{"enforcement_paused":true}` blocks new applies and sets `enforcement_paused: true` inside signed bundles.
- **Split-privilege write credentials**: non-Shirudo guardrails **never** reuse the read-only `secret_enc`. Set a dedicated write secret/role via `POST /api/ptaas/defence/assets/{id}/write-credential`, or strip it with `POST /api/ptaas/defence/assets/{id}/revoke-enforcement`.

---

## REST API endpoints & curl examples

All paths below are prefixed with `$CYBER_URL/api/ptaas`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/defence/policies/catalog` | Supported kinds, providers, modes, action vocab |
| `GET` / `POST` | `/defence/policies` | List policies / create policy (256 KiB cap) |
| `GET` / `PATCH` / `DELETE` | `/defence/policies/{id}` | Read (+ revisions) / update (new rev) / 5-phase safe delete |
| `POST` | `/defence/policies/{id}/preview` | Dry-run compile, matched assets, `partial_ebpf_notes` |
| `POST` | `/defence/policies/{id}/mode` | Switch `observe`\|`enforce` (`{"mode":"...","propose_rollout":true}`) |
| `POST` | `/defence/policies/{id}/rollout` | Rollout (`{"asset_ids":[...],"canary_asset":"...","approve_now":false}`) |
| `GET` / `POST` | `/defence/actions` | List actions (`?asset=&status=`) / propose custom action |
| `POST` | `/defence/actions/{id}/approve` | Approve & apply pending action |
| `POST` | `/defence/actions/{id}/reject` | Reject pending action (`{"reason":"..."}`) |
| `POST` | `/defence/actions/{id}/rollback` | Emergency rollback (`{"reason":"..."}`) |
| `GET` / `PUT` | `/defence/enforcement` | Read or toggle global kill switch |
| `GET` | `/defence/client-ip` | Return caller `{ip, cidr, family}` for one-click SSH/ingress allowlisting |

### End-to-end curl walkthrough
```bash
# 1. Create a firewall policy in enforce mode (default)
POLICY_ID=$(curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/policies" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{
    "name": "Block C2 IP",
    "kind": "firewall",
    "selector": {},
    "spec": {
      "mode": "enforce",
      "outbound": { "default": "accept", "deny_to": ["198.51.100.42/32"], "log": true }
    }
  }' | jq -r .policy.id)

# 2. Preview matched hosts & Partial eBPF compatibility notes
curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/policies/$POLICY_ID/preview" \
  -H "Authorization: $CYBER_TOKEN" | jq '{matched: .matched_assets, notes: .partial_ebpf_notes}'

# 3. Roll out to canary host and approve immediately
curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/policies/$POLICY_ID/rollout" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d "{\"asset_ids\":[\"$CANARY_ASSET_ID\"],\"approve_now\":true}" | jq .

# 4. Wait until action reaches status == "verified"
curl -fsS "$CYBER_URL/api/ptaas/defence/actions?asset=$CANARY_ASSET_ID" \
  -H "Authorization: $CYBER_TOKEN" | jq '.items[0] | {id, status, policy_revision}'

# 5. Optional: switch mode between observe and enforce & propose rollout to applied hosts
curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/policies/$POLICY_ID/mode" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{"mode":"observe","propose_rollout":true}' | jq .

# 6. Emergency rollback (if needed)
curl -fsS -X POST "$CYBER_URL/api/ptaas/defence/actions/$ACTION_ID/rollback" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{"reason":"false positive on staging"}' | jq .

# 7. Safe delete (unapplies from all hosts + verifies clean)
curl -fsS -X DELETE "$CYBER_URL/api/ptaas/defence/policies/$POLICY_ID" \
  -H "Authorization: $CYBER_TOKEN" | jq .
```

---

## MCP tool reference (`POST /mcp`)

Invoke via JSON-RPC 2.0 `tools/call` against `POST $CYBER_URL/mcp` with `Authorization: $CYBER_TOKEN`.

### Policy & action tools
| Tool | Required args (`*`) & key optional args | Behavior |
|---|---|---|
| `defence_policy_catalog` | — | List supported kinds, providers, and modes |
| `defence_policy_list` | — | List all org policies |
| `defence_policy_create` | `name*`, `kind*`, `spec*`, `description`, `selector` | Defaults omitted `shield.mode` to `"enforce"` and blocks unsafe BPF helpers |
| `defence_policy_update` | `policy_id*`, `name`, `description`, `selector`, `spec` | Appends immutable revision without mutating hosts |
| `defence_policy_propose` | `name*`, `kind*`, `spec*`, `asset_id`, `canary_asset`, `selector`, `target_summary` | Host-agent kinds only (`firewall\|sandbox\|shield\|watch`); creates policy and (if `asset_id` set) queues `policy_apply` action. Alias: `defence_shirudo_policy_propose` |
| `defence_policy_preview` | `policy_id*` | Dry-run compile, matched assets, `partial_ebpf_notes` |
| `defence_action_list` | `asset_id`, `status` | List defence actions |
| `defence_action_propose` | `asset_id*`, `policy_id`, `policy_revision_id`, `action_kind`, `rollback_plan`, `canary_asset`, `target_summary`, `planned_diff` | Propose `policy_apply`, `remediate`, or `rollback` |
| `defence_action_approve` | `action_id*` | Approve & apply pending action |
| `defence_action_rollback` | `action_id*`, `reason` | Execute stored rollback plan immediately |

### Response-engine tools (automated, observe-only)
| Tool | Required args (`*`) & key optional args | Behavior |
|---|---|---|
| `defence_response_rules_list` | — | The org's response rules (conditions, tunable detection params, TTL, budget), the engine switch state, and the managed `response_watch` policy's watched sources with expiry. Read-only |
| `defence_response_rule_create` | `name*`, `kinds*`, `sources`, `min_severity`, `min_hits`, `ttl_minutes`, `max_ips`, `lookback_minutes`, `enabled`, `notes`, `params` | Create a rule: on match the engine adds the source IP to the managed Response watch policy (observe-only) for `ttl_minutes`. Slice one action: `watch_source_ip`. The engine switch (default off, operator-only) still gates firing |
| `defence_response_rule_update` | `rule_id*`, (same optional fields as create) | Update conditions/budgets/enabled; existing fires keep their original expiry |
| `defence_response_rule_delete` | `rule_id*` | Delete rule; its fire-ledger rows cascade and the next pass drops its watched IPs |

**Response-engine doctrine.** The engine automates the *observe* rung of the response ladder only:
matching a detection signal (correlated attack pattern from enforcement events, or a canary trip) adds
the source IP to the org's managed `response_watch` watch policy — observe-only, delivered through the
normal safe rollout. Every entry carries a TTL (`ttl_minutes`, 15m–30d) and expires on its own, even
with the engine off. Budgets are hard: per-rule `max_ips` (1–256), an org-wide 256-IP cap, and a
per-tick fire cap; refused matches land in the append-only fire ledger as honest skips
(`skipped_budget`, `skipped_private_ip`, …), never silently. The engine switch
(`defence_settings` key `defence_response_engine`, `PUT /api/ptaas/defence/response/engine`,
operators only) defaults **off** — rules never fire until an operator turns it on. Private, loopback
and metadata sources are never watched; `imds_access` correlations carry no external source and never
match. Anything that touches traffic (shape, clamp, deny, divert) is out of scope for this engine by
design — counter-offence is not a feature.

### Egress / Data-Transfer Volume Alert Policies
| Tool | Required args (`*`) & key optional args | Behavior |
|---|---|---|
| `defence_egress_alert_rules_list` | — | List org egress/ingress byte-volume alert policies |
| `defence_egress_alert_rule_create` | `name*`, `threshold_bytes*`, `direction` (`egress\|ingress\|both`), `metric` (`tx_bytes\|rx_bytes\|total_bytes`), `group_by` (`asset\|asset_dst\|asset_domain\|asset_country\|asset_service\|org`), `window_minutes` (5–10080), `cooldown_minutes` (5–10080), `severity`, `asset`, `enabled`, `conditions` (`public_only`, `proto`, `dst_ports`, `exclude_dst_ports`, `dst_cidrs`, `exclude_dst_cidrs`, `dst_domains`, `exclude_dst_domains`, `dst_countries`, `exclude_dst_countries`, `service_contains`) | Create a rolling byte-volume alert policy (evaluated every 2 minutes against `defflows`; notifies portal + configured Slack/Discord/email alert channels) |
| `defence_egress_alert_rule_update` | `rule_id*`, (any subset of create fields) | True partial patch — omitted fields keep their existing values |
| `defence_egress_alert_rule_delete` | `rule_id*` | Delete policy; fired alerts in `defence_egress_alerts` are preserved (non-cascading ledger) |
| `defence_egress_alerts_list` | `status` (`open\|acked\|resolved`), `asset_id`, `rule_id`, `limit` | List fired egress volume alerts with byte totals and top destination evidence |
| `defence_egress_alert_triage` | `alert_id*`, `status*` (`open\|acked\|resolved`), `note` | Acknowledge or resolve a fired egress alert |

**Egress alert guardrails.** `exclude_dst_domains` allowlists only skip traffic whose destination domain
is **DNS-verified** (`dst_domain_verified=true` from correlated egress DNS query + response, agreeing
with any TLS SNI), preventing malware from bypassing allowlists with a forged SNI. Effective alert
suppression is `max(cooldown_minutes, window_minutes)` so a single transfer does not re-alert every
tick inside a long window.

### Asset, onboarding, rules & exceptions tools
| Tool | Required args (`*`) & key optional args | Behavior |
|---|---|---|
| `defence_assets` | — | List all defence assets |
| `defence_checks` | `asset_id*` | Latest evaluated posture checks |
| `defence_run_checks` | `asset_id*` | Trigger immediate read-only inspection / GitHub scan |
| `defence_agent_instructions` | `asset_id*`, `check_id*` | Remediation brief for one finding |
| `defence_shirudo_install_instructions` | `asset_id*`, `api_base` | Generate onboarding bundle & single-use `she_` token |
| `defence_shirudo_complete_enrollment` | `asset_id*`, `evidence*`, `ek_fingerprint`, `running_tree`, `node_version` | Verify TPM 2.0 attestation & connect Full Shirudo node |
| `defence_rules_catalog` / `defence_rules` | — | Custom posture rule schema & list |
| `defence_rule_preview` / `defence_rule_save` / `defence_rule_delete` | `asset_id*`/`rule_id*` | Dry-run, save, or delete custom posture rules |
| `defence_exceptions` / `defence_exception_add` / `defence_exception_revoke` | `asset_id*`/`exception_id*` | List, add, or revoke check exceptions |

### Example MCP call (`curl`)
```bash
curl -fsS -X POST "$CYBER_URL/mcp" \
  -H "Authorization: $CYBER_TOKEN" -H 'content-type: application/json' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "defence_policy_preview",
      "arguments": { "policy_id": "pol_01..." }
    }
  }' | jq .
```
