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
| **`partial_ebpf` (Linux host)** | Stock Linux VM / bare metal (Ubuntu, Debian, RHEL, Rocky, AL2023, Alpine) | `force-field-install.sh` → `systemd` (`cyberd.service` + `cyberd-watchdog.timer`), no reboot |
| **`partial_ebpf` (Kubernetes)** | K8s cluster nodes | `DaemonSet` in `helix-cyber` namespace (`ghcr.io/helixml/cyberd:latest`), `--cluster-enroll` auto-registers child node assets `k8s://<cluster>/<node>` |
| **`full_shirudo`** | Pre-built Shirudo VM with TPM 2.0 + zero conflicting BPF stacks | Offline TPM attestation + OCI `.bee` uPatch trees (`shirudo-upatch-tree/1`). Never mutates GRUB |
| **Canary-only (`--roles canary`)** | Honeypots / decoy servers | Runs with **zero Linux capabilities** and `ProtectSystem=strict` (also symlinked as `/usr/local/bin/canary-agent`) |

## Start here

| You want to | Read |
|---|---|
| Run preflight, install on Linux (`systemd`), deploy the K8s DaemonSet, manage node labels, upgrade, or uninstall | [reference/linux-and-k8s.md](reference/linux-and-k8s.md) |
| Manage signing authorities (`managed` vs `byok_vouched`), `.hxsb` bundles, OCI uPatch trees, Full Shirudo TPM attestation, dead-man rollback, or backend env vars | [reference/full-shirudo-and-bundles.md](reference/full-shirudo-and-bundles.md) |
| Author and roll out firewall, sandbox, eBPF shield, or watch policies | [helix-defence-policies](../helix-defence-policies/SKILL.md) |
| Read logs, metrics, topology, `bpftool`/`nft` state, or troubleshoot rollbacks | [helix-defence-observability](../helix-defence-observability/SKILL.md) |

## Quickest Linux host enroll

```bash
# 1. Read-only preflight FIRST (exits 3 on blockers WITHOUT burning the enroll token)
curl --proto '=https' --tlsv1.2 -fsSL "$CYBER_URL/api/ptaas/defence/shirudo/v1/install.sh" \
  | bash -s -- --check-only

# 2. Mint a single-use she_... enrollment token (15m TTL) from the portal:
#    POST $CYBER_URL/api/ptaas/defence/assets/{asset_id}/shirudo/bundle
#    or MCP: defence_shirudo_install_instructions(asset_id)
umask 077 && printf '%s' "$ENROLL_TOKEN" > /tmp/cyberd.tok

# 3. Install & enroll (installer passes token via 0600 file and deletes it)
curl --proto '=https' --tlsv1.2 -fsSL "$CYBER_URL/api/ptaas/defence/shirudo/v1/install.sh" \
  -o /tmp/force-field-install.sh
sudo bash /tmp/force-field-install.sh \
  --enroll-token-file /tmp/cyberd.tok \
  --api "$CYBER_URL"
rm -f /tmp/cyberd.tok /tmp/force-field-install.sh

# 4. Verify live daemon + kernel features
sudo cyberd status
sudo cyberd selftest
```

For Kubernetes, fetch the rendered DaemonSet YAML from the portal (`GET /defence/assets/{id}/shirudo/install-prompt` or `POST /defence/assets/{id}/shirudo/bundle`) and apply it — see [reference/linux-and-k8s.md](reference/linux-and-k8s.md).

## Rules that bite

1. **Always run `--check-only` before enrolling.** Unsupported OS/arch, unprivileged containers, or Full Shirudo blockers fail fast with exit code `3` without burning the 15-minute `she_...` token.
2. **Never pass `she_...` in `cyberd` CLI argv.** Put it in a `0600` file (`--enroll-token-file`) or stdin (`-`). `cyberd install` deletes the token file automatically unless `--cluster-enroll` or under `/var/run/secrets/`.
3. **Container images MUST include `nftables`.** Stock `ghcr.io/helixml/cyberd:latest` installs `nftables` (`apk add nftables`). Custom images without `nft` fail every `firewall` policy apply.
4. **K8s DaemonSet uses `hostPID: false` + `/host/proc` mount.** Do not omit the host `/proc` → `/host/proc` mount or `/sys/fs/bpf` (`mountPropagation: HostToContainer`), or self-exclusion, multi-netns `SOCK_DESTROY`, and flow attribution break.
5. **`/etc/cyberd/node-labels.env` is operator-owned after first seed.** Enrollment writes it once; later bundles never overwrite it and will refuse to apply if `node_selector` does not match local labels.
6. **Updates are manual-only (`sudo cyberd update`).** `cyberd` never auto-updates itself; it verifies OCI manifest digest + `SHA256SUMS` before atomic swap.
7. **Rollback flag quirk.** `cyberd help` prints `[--recover]`, but the actual flag parsed by `cyberd rollback` is **`--force`** (`sudo cyberd rollback --force`).
