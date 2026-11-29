---
name: helix-cyberd-deploy
description: Use when installing, enrolling, configuring, upgrading, or uninstalling `cyberd` (Force Field / Partial eBPF) on Linux hosts or Kubernetes clusters, onboarding Full Shirudo TPM 2.0 VMs, managing signing authorities or OCI uPatch trees, or configuring dead-man's switch rollback and backend cyberd settings.
---

# Deploying & Enrolling `cyberd` (Force Field & Shirudo)

`cyberd` is a single static Go binary (`CGO_ENABLED=0`, `linux/amd64` + `linux/arm64`) that enforces
Helix Cyber Defence policies and Tripwire canaries on Linux hosts and Kubernetes nodes. Every policy
bundle is verified offline with dual **ML-DSA-87 + Ed25519** signatures and applied under a
**90-second dead-man's switch** that auto-rolls back if SSH, Kubernetes, or portal connectivity breaks.

## Deployment modes

| Mode | Target | How it runs |
|---|---|---|
| **`partial_ebpf` (Linux host)** | Stock Linux VM / bare metal (Ubuntu, Debian, RHEL, Rocky, AL2023, Alpine) | `cyberd-install.sh` (served by the portal) → native `.deb`/`.rpm`/`.apk` or static binary → `systemd` (`cyberd.service` + `cyberd-watchdog.timer`), no reboot |
| **`partial_ebpf` (Kubernetes)** | K8s cluster nodes | Helm chart `oci://ghcr.io/helixml/charts/cyberd` → DaemonSet in `helix-cyber`; each pod cluster-enrolls as child asset `k8s://<cluster>/<node>` |
| **`full_shirudo`** | Pre-built Shirudo VM with TPM 2.0 + zero conflicting BPF stacks | `force-field-install.sh`; offline TPM attestation + OCI `.bee` uPatch trees (`shirudo-upatch-tree/1`). Never mutates GRUB |
| **Canary-only (`--roles canary`)** | Honeypots / decoy servers | Runs with **zero Linux capabilities** and `ProtectSystem=strict` (also symlinked as `/usr/local/bin/canary-agent`) |

## Start here

| You want to | Read |
|---|---|
| Install on Linux (`systemd`), install the Helm chart on Kubernetes, manage node labels, upgrade, or uninstall | [reference/linux-and-k8s.md](reference/linux-and-k8s.md) |
| Manage signing authorities (`managed` vs `byok_vouched`), `.hxsb` bundles, OCI uPatch trees, Full Shirudo TPM attestation, dead-man rollback, or backend env vars | [reference/full-shirudo-and-bundles.md](reference/full-shirudo-and-bundles.md) |
| Author and roll out firewall, sandbox, eBPF shield, or watch policies | [helix-defence-policies](../helix-defence-policies/SKILL.md) |
| Read logs, metrics, topology, `bpftool`/`nft` state, or troubleshoot rollbacks | [helix-defence-observability](../helix-defence-observability/SKILL.md) |

## Quickest enroll

Mint a single-use `she_...` token (15m TTL) first: portal setup panel,
`POST $CYBER_URL/api/ptaas/defence/assets/{asset_id}/shirudo/bundle`, or MCP
`defence_shirudo_install_instructions(asset_id)`. The bundle's `cyberd_install_cmd` /
`helm_install_cmd` are these commands with the token filled in.

**Linux host** (detects amd64/arm64 and dpkg/rpm/apk, verifies the download against the OCI
digest + `SHA256SUMS`, pipes the token to `cyberd install --enroll-token-file -`):

```bash
export CYBERD_ENROLL_TOKEN='she_...'
curl --proto '=https' --tlsv1.2 -fsSL "$CYBER_URL/cyberd-install.sh" \
  | sudo --preserve-env=CYBERD_ENROLL_TOKEN bash -s -- --url "$CYBER_URL"
sudo cyberd status
```

**Kubernetes** (Helm 3.8+, bash/zsh — `<(...)` keeps the token off disk and out of argv):

```bash
helm upgrade --install cyberd oci://ghcr.io/helixml/charts/cyberd \
  --namespace helix-cyber --create-namespace \
  --set portal.url="$CYBER_URL" --set cluster.name=<cluster-asset-endpoint> \
  --set-file enrollment.token=<(printf '%s' 'she_...')
kubectl -n helix-cyber rollout status ds/cyberd
```

See [reference/linux-and-k8s.md](reference/linux-and-k8s.md) for flags, upgrades, and uninstall.

## Rules that bite

1. **Full Shirudo: run `force-field-install.sh --check-only` before enrolling.** Blockers exit `3` without burning the 15-minute `she_...` token. `cyberd-install.sh` reads the token before downloading anything and refuses tokens passed as arguments.
2. **Never pass `she_...` in `cyberd` CLI argv.** Put it in a `0600` file (`--enroll-token-file`) or stdin (`-`). `cyberd install` deletes the token file automatically unless `--cluster-enroll` or under `/var/run/secrets/`.
3. **Container images MUST include `nftables`.** Stock `ghcr.io/helixml/cyberd:latest` installs `nftables` (`apk add nftables`). Custom images without `nft` fail every `firewall` policy apply.
4. **Kubernetes = the Helm chart, not hand-written YAML.** The chart keeps `hostPID: false` + read-only `/host/proc`, `/sys/fs/bpf` with `mountPropagation: HostToContainer`, and the 0400 token Secret; hand-rolled manifests that drop any of these break self-exclusion, multi-netns `SOCK_DESTROY`, and flow attribution.
5. **`/etc/cyberd/node-labels.env` is operator-owned after first seed.** Enrollment writes it once; later bundles never overwrite it and will refuse to apply if `node_selector` does not match local labels.
6. **Updates are manual-only.** `cyberd` never auto-updates itself. Upgrade hosts by re-running `cyberd-install.sh` (or `… | sudo bash -s -- upgrade`; enrollment is kept) and clusters with `helm upgrade --reuse-values`.
7. **Rollback flag quirk.** `cyberd help` prints `[--recover]`, but the actual flag parsed by `cyberd rollback` is **`--force`** (`sudo cyberd rollback --force`).
