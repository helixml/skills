---
name: helix-defence-policies
description: Use when creating, editing, previewing, rolling out, promoting (observe to enforce), rolling back, or deleting Helix Cyber Defence / Force Field / Shirudo policies — including firewall/security groups, workload sandboxes, eBPF shields (HTTP, sysctl, LSM, custom BPF), and file/IP watches — via MCP tools, REST API, or the portal UI.
---

# Helix Defence Policies (Force Field & Shirudo)

Helix Cyber enforces host and Kubernetes protection through declarative policies compiled into
cryptographically signed bundles and applied by **`cyberd`** (or Full Shirudo).

## Mental model & terminology

The same system uses a few names across UI, DB, and wire formats — do not confuse them:

| Name you see | What it actually means |
|---|---|
| **Force Field** / `partial_ebpf` | Stock Linux + Kubernetes enforcement driven by `cyberd` (nftables + CO-RE eBPF + `SOCK_DESTROY` + systemd drop-ins). No custom kernel or reboot. |
| **Full Shirudo** / `full_shirudo` | Pre-built Shirudo VMs with TPM 2.0 measured boot and signed `.bee` OCI uPatch trees. Required for inline `ebpf_source` and sandbox glob `deny_create`/`deny_rename`/`deny_write`. |
| **Provider `shirudo`** | The portal's provider value for **all** host-agent assets (both `cyberd`/`partial_ebpf` and `full_shirudo`). UI labels it `"Host agent"` or `"cyberd"`. |
| **DB/API/MCP kinds** | Canonical short names: `firewall`, `sandbox`, `shield`, `watch`. Legacy `shirudo.*` aliases are accepted and normalized on read/write. |
| **OCI wire kinds** | Signed OCI uPatch tree manifests always use the `shirudo.*` prefix (`shirudo.firewall`, `shirudo.sandbox`, `shirudo.shield`, `shirudo.watch`, `shirudo.revoke`). |

## The 4 host-agent policy kinds

| Kind | What it controls | Mode support | Supported nodes |
|---|---|---|---|
| `firewall` | Inbound/outbound port + CIDR allow/deny/watch (Security Groups), optional workload-scoped outbound | `observe` \| `enforce` | `partial_ebpf` (`cyberd`) **only** |
| `sandbox` | Per-service / per-pod egress, exec, and write confinement | `observe` \| `enforce` | `partial_ebpf` & `full_shirudo` |
| `shield` | Typed kernel eBPF modules: HTTP API path shield, per-IP rate limit (`rate_limit`), sysctl guard, BPF-LSM (socket/exec/open), custom `.bpf.c` | `observe` \| `enforce` | Typed shields on both; custom `.bpf.c` on `full_shirudo` only |
| `watch` | Kernel file-open watches (`host_files`/`files`) and watched IPs (`ips`) | **Always observe-only** | `partial_ebpf` & `full_shirudo` |

Non-host guardrail kinds (`github.actions_policy`, `gcp.firewall_guardrail`, `aws.sg_guardrail`,
`ssh.nft_policy`, `ssh.sshd_policy`) require separate opt-in write credentials and default to
read-only — see [reference/rollout-and-api.md](reference/rollout-and-api.md).

## Start here

| You want to | Read |
|---|---|
| Write network protection / Security Group (`firewall`) rules, SSH guards, default-drop DNS, or workload egress rules | [reference/network-firewall.md](reference/network-firewall.md) |
| Write eBPF `shield`, `sandbox`, or `watch` policies, or check kernel version / `lsm=bpf` requirements | [reference/ebpf-shields.md](reference/ebpf-shields.md) |
| Authenticate, run the create → preview → rollout → mode-switch → rollback → delete loop via REST API or MCP | [reference/rollout-and-api.md](reference/rollout-and-api.md) |
| Configure the automated response engine (detection signals → TTL-bounded observe-only watch) | [reference/rollout-and-api.md](reference/rollout-and-api.md#response-engine-tools-automated-observe-only) |
| Install or enroll `cyberd` / K8s DaemonSet / Full Shirudo nodes first | [helix-cyberd-deploy](../helix-cyberd-deploy/SKILL.md) |
| Inspect simulated/blocked metrics, event logs, topology, or host `bpftool`/`nft` state | [helix-defence-observability](../helix-defence-observability/SKILL.md) |

## Safe rollout loop (always follow this order)

**Editing or creating a policy NEVER mutates any host.** Changes only reach hosts through an
approved `defence_actions` rollout.

1. **Create in `enforce` mode by default** — `POST /api/ptaas/defence/policies` or MCP `defence_policy_create` with `"mode": "enforce"` (only use `"mode": "observe"` when the operator explicitly asks for log-only simulation or when dry-running an unfamiliar rule).
2. **Dry-run preview** — `POST /api/ptaas/defence/policies/{id}/preview` or MCP `defence_policy_preview`. Check `matched_assets`, eligibility, and `partial_ebpf_notes` (features silently unsupported on stock Linux).
3. **Roll out to a canary host first** — `POST /api/ptaas/defence/policies/{id}/rollout` with `asset_ids: ["<canary>"]` (or MCP `defence_policy_propose` + `defence_action_approve`). Wait for action `status == "verified"` (confirmed by signed heartbeat; `cyberd`'s 90s dead-man rollback protects host reachability automatically).
4. **Verify enforcement metrics & events** — query `GET /api/ptaas/defence/enforcement/metrics?policy=<id>&range=1h` and `GET /api/ptaas/defence/enforcement/events?policy=<id>&range=1h` to confirm expected blocks and zero unintended disruption, then roll out to the rest of the fleet (`canary_asset` enforced automatically).
5. **Switch mode if needed (`observe` ↔ `enforce`)** — `POST /api/ptaas/defence/policies/{id}/mode` with `{"mode":"enforce","propose_rollout":true}` (or `"observe"` to temporarily drop back to log-only), approve canary first, then fleet.

## Rules that bite

1. **Auth is a Cyber portal token, NOT `HELIX_API_KEY`.** Authenticate to `$CYBER_URL/api/collections/users/auth-with-password` and send `Authorization: $CYBER_TOKEN` on both REST (`/api/ptaas/defence/...`) and MCP (`POST $CYBER_URL/mcp`). Policy writes require org role `owner`, `admin`, or `operator`.
2. **SSH anti-lockout guard rejects unsafe firewalls.** `inbound.deny_from` never allows `0.0.0.0/0` or `::/0`. Setting `inbound.default: "drop"` or blocking TCP/22 without an explicit SSH allow rule fails validation unless you explicitly set `allow_no_ssh: true` (or `allow_restricted_ssh: true` for narrowed CIDRs). HTTP shields also forbid port `22` and root path `"/"`.
3. **`approve_now` is the rollout flag, not `auto_approve`.** On `POST /defence/policies/{id}/rollout`, pass `{"asset_ids":[...],"canary_asset":"...","approve_now":true}` if approving immediately. Without a verified canary, non-canary rollouts specifying `canary_asset` return HTTP `409`.
4. **Every action needs a `rollback_plan`.** Direct `POST /defence/actions` returns HTTP `409` if `rollback_plan` is empty (`policy_apply` rollouts auto-populate it). Emergency `POST /defence/actions/{id}/rollback` works **even when the asset is paused or the global kill switch is OFF**.
5. **Safe delete blocks while `verifying`.** `DELETE /defence/policies/{id}` runs a 5-phase unapply + verify-clean flow and returns HTTP `409` if any action is mid-`verifying`. Offline hosts automatically drop deleted/disabled policies on their next poll.
6. **Multi-policy merge precedence.** When multiple policies apply to one `cyberd` host, strictest mode wins (`enforce` > `observe`, `drop` > `accept`). **Gotcha:** merged `firewall.outbound` workload scope (`unit`, `cgroup`, `k8s_namespace`, `k8s_pod_labels`) takes the **first non-empty** value across merged firewall plans — use `sandbox` or `shield` for independent per-workload rules on the same host.
7. **Kill switch asymmetry.** Host-agent (`shirudo`) enforcement defaults **ON** unless an operator explicitly turns the global kill switch OFF; Cloud/SSH/CI providers default **OFF** (read-only).
