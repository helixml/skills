<div align="center">
<img alt="logo" src="https://helix.ml/assets/helix-logo.png" width="250px">

<br/>
<br/>

</div>

<p align="center">
  <a href="https://app.helix.ml/">SaaS</a> •
  <a href="https://helix.ml/docs">Docs</a> •
  <a href="https://discord.gg/VJftd844GE">Discord</a>
</p>

# Helix agent skills

Agent skills for [Helix](https://github.com/helixml/helix) — a private agent fleet with
spec-driven coding. They teach a coding agent how to drive a Helix control plane from the
`helix` CLI: manage the Kanban board, dispatch and steer spec tasks, upload files and build
knowledge bases, configure agents, and install or debug a deployment.

![Helix](static/helix.png)

## Install

```bash
npx skills add helixml/skills
```

Or copy the directories you want out of `skills/` into your agent's skills directory
(`.claude/skills/`, `.agents/skills/`, …).

## Skills

| Skill | Use it for |
|---|---|
| [helix-session](skills/helix-session/SKILL.md) | **Running inside Helix?** Start here: what is already in your environment, and how to get a secret. |
| [helix-cli](skills/helix-cli/SKILL.md) | Install and authenticate the CLI, the command map, orgs/teams/members/secrets/providers, and the `helix api` escape hatch. |
| [helix-board](skills/helix-board/SKILL.md) | Projects and the Kanban board: project YAML, listing the board, creating and moving cards, labels, assignees, WIP limits, approvals, archiving. |
| [helix-spec-tasks](skills/helix-spec-tasks/SKILL.md) | Running work: start a task, watch and chat with its agent, exec in its sandbox, screenshot and stream the desktop, drive standalone sandboxes. |
| [helix-files](skills/helix-files/SKILL.md) | Getting files into Helix: filestore uploads, knowledge/RAG indexing and search, spec-task attachments, files in and out of containers. |
| [helix-artifacts](skills/helix-artifacts/SKILL.md) | Build and publish project-scoped static pages, compiled SPAs, PDFs, and images, then update, verify, list, or delete them. |
| [helix-agents](skills/helix-agents/SKILL.md) | Agent YAML (system prompts, OpenAPI tools, MCP servers, tests), chatting with agents, models and provider endpoints. |
| [helix-bot-builder](skills/helix-bot-builder/SKILL.md) | helix-org bots end to end: prompts that work as runbooks, harness/model choice, bot instances and the app-key gateway for customer-facing support bots, tested page libraries as repo skills, troubleshooting, and graded eval suites (`helix org bots`, `helix org instances`, `helix org eval`, `helix session`). |
| [helix-deploy](skills/helix-deploy/SKILL.md) | Install and debug: control plane on Compose or Helm, the **Hydra sandbox runner** that actually runs agent desktops, runtime config, health checks, logs, troubleshooting. |
| [helix-e2e](skills/helix-e2e/SKILL.md) | Prove a deployment works end to end: org → project → agent → task → chat → approve → PR → cleanup. |
| [helix-defence-policies](skills/helix-defence-policies/SKILL.md) | Helix Cyber Defence / Force Field / Shirudo policies: network firewalls (Security Groups), workload sandboxes, eBPF shields (HTTP, sysctl, LSM, custom BPF), file/IP watches, canary-first rollout, rollback, safe delete, REST API and MCP tools. |
| [helix-cyberd-deploy](skills/helix-cyberd-deploy/SKILL.md) | Install, enroll, and upgrade `cyberd` on Linux (`systemd`) and Kubernetes (`DaemonSet`), onboard Full Shirudo TPM 2.0 VMs, manage ML-DSA-87 + Ed25519 signing authorities, `.hxsb` bundles, OCI uPatch trees, and 90s dead-man rollback. |
| [helix-defence-observability](skills/helix-defence-observability/SKILL.md) | Query enforcement metrics, blocked/simulated event logs, IOC exports, live service topology, and host resources; inspect `cyberd`, `bpftool` (13 programs / 19 maps), and `nftables` (`table inet helix_cyberd`); troubleshoot rollbacks and degraded hooks. |
| [helix-forensics](skills/helix-forensics/SKILL.md) | Investigate security incidents in Helix Cyber: unified search across indexed evidence files (`.log`/`.json`/`.gz`/`.zst`) and live Defence telemetry, entity blast-radius pivot, raw log line reader and streaming grep, and incident/timeline/IOC management via REST and MCP. |

## Quick start

> The `spectask board|get|create|update|move|…` commands used below are newer than the latest
> release (2.12.3) — see [Version note](#version-note). On a released binary, use
> `helix project tasks <project-id>` and the `helix api` forms each skill gives inline.

```bash
export HELIX_URL=https://your-helix.example.com
export HELIX_API_KEY=hl-...            # Account → API Keys in the web UI
export HELIX_ORG=your-org              # optional default

helix organization list                            # check auth
helix project list                                 # find a project
helix spectask board --project prj_01xxx           # read the board
helix spectask start --project prj_01xxx --agent app_01yyy \
  -n "Add dark mode" --prompt "Users want a dark theme"
```

## Version note

The board and task-lifecycle commands (`helix spectask board|get|create|update|move|label|
attach|attachments|approve|archive|delete|progress`, and addressing a task by `spt_…` in
`send`/`interact`) come from [helixml/helix#3033](https://github.com/helixml/helix/pull/3033),
which is merged to `main` and ships in the first release after 2.12.3. Every skill that uses
them also gives the `helix api` equivalent, so the guidance holds on older binaries too.

Check with `helix spectask --help`. On a binary that predates them the failure is misleading —
cobra treats `board` as a stray positional and reports the flag instead:

```
$ helix spectask board --project prj_01xxx
Error: unknown flag: --project
```

That means "your binary is too old", not "wrong flag".

## Contributing

Each skill is one directory under `skills/` containing a `SKILL.md`, plus an optional
`reference/` directory:

```
skills/helix-something/
  SKILL.md              # router: concept, the common path, a table of pointers
  reference/
    some-domain.md      # loaded only when that domain is the task
```

```markdown
---
name: helix-something
description: Use when <specific triggering conditions and symptoms>.
---
```

These skills are loaded on every Helix run, so context cost is a feature requirement, not a
nicety. Two rules follow:

- **`description` states when to reach for the skill, not what it contains.** An inventory of
  everything a skill covers widens the trigger surface until the skill fires on every run, and
  invites agents to answer from the description instead of reading the body.
- **`SKILL.md` stays a router.** Keep it well under 500 lines. Anything a task needs only
  sometimes belongs in `reference/`, linked exactly one level deep so the file is read whole.
  Give reference files over 100 lines a `## Contents` list.

Keep commands verified against a real control plane — check `helix <command> --help` before
documenting a flag, and mark anything that isn't in a released binary yet. Time-sensitive
notes go in a collapsed `## Old patterns` block at the end of the file, not inline.
