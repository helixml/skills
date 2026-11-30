# Signing Authorities, `.hxsb` Bundles, OCI uPatch Trees, Full Shirudo & Dead-Man Rollback

## Contents
- Dual cryptography & signing authorities (`managed` vs `byok_vouched`)
- Signed `.hxsb` shield bundles & offline verification
- OCI uPatch trees (`shirudo-upatch-tree/1`)
- Full Shirudo TPM 2.0 onboarding & keepalives
- 90-second dead-man's switch & bundle quarantine
- Backend configuration env vars

---

## Dual cryptography & signing authorities (`managed` vs `byok_vouched`)

Every policy bundle and OCI uPatch tree manifest is signed with **two algorithms simultaneously**:
1. **FIPS 204 ML-DSA-87** (OID `2.16.840.1.101.3.4.3.19`, pure-Go `crypto/mldsa`, zero CGO)
2. **Ed25519** (PKCS#8 PEM)

- **Domain separation**: `DualSignatureContext = "helix-cyberd-v1"`. Ed25519 signs
  `context || 0x00 || raw_manifest_bytes`; ML-DSA-87 signs deterministically with `Context: context`.
  Verification requires **both** signatures to pass.
- **Key ID**: first 16 hex characters of `SHA256(mldsa87Pub || ed25519Pub)`.

### Managing signing authorities
- Endpoints: `GET /api/ptaas/defence/shirudo/authorities`, `POST .../authorities`, `GET .../authorities/{id}`.
- **Custody modes**:
  - `managed`: the portal generates both keypairs and seals private keys in `credstore` (`PTAAS_CREDENTIAL_KEY`). Bundles and OCI ops sign automatically on approval.
  - `byok_vouched`: the customer holds the private signing key offline. Approvals return `awaiting_customer_sign: true` plus the exact CLI `sign_cmd` to run offline.

---

## Signed `.hxsb` shield bundles & offline verification

When `cyberd` polls the portal (`GET /api/ptaas/defence/shirudo/v1/policy`, every 60s ±10% jitter,
`Authorization: Bearer shk_...`), it receives a dual-signed `PolicyEnvelope`
(`helix-policy-envelope/1`) pointing to an immutable bundle URL:
`GET /api/ptaas/defence/shirudo/v1/bundles/{sha256}`.

### Bundle structure
- **Media type**: `application/vnd.helix.shield-bundle.v1+tar+zstd` (schema `helix-shield-bundle/1`).
- **Deterministic USTAR tar + zstd** (`mtime=0`, mode `0644`, sorted filenames) containing:
  - `manifest.json` (`BundleManifest`: `org_id`, `authority_id`, `asset_id`, strictly monotonic `policy_seq`, `issued_at`, `expires_at` [24h TTL; cached & reused while content hash matches and >1h left], `enforcement_enabled`, `enforcement_paused`, merged `force_field` plan, `node_selector`, `node_labels`, `file_digests`, and `self_test`)
  - `manifest.sig` (`DualSignature`)
  - `host_controls/force_field.json` (plus any custom signed `.bpf.o` files)

### Offline verification checks (`VerifyBundleOffline` — executed BEFORE trusting any field)
1. 32 MiB zip-bomb cap; rejects non-regular tar entries, path traversal, and duplicate filenames.
2. Verifies **both** ML-DSA-87 and Ed25519 signatures over the exact raw `manifest.json` bytes against `/etc/cyberd/authority.json` (and rejects any key in `revoked_key_ids`).
3. Confirms `org_id`, `authority_id`, and `asset_id` match local identity.
4. Anti-rollback: `policy_seq` must be strictly `> LastAppliedSeq`.
5. Anti-freeze: `expires_at` not expired; `issued_at` within ±10 minutes clock skew.
6. Exact file count and constant-time SHA-256 verification of every entry against `file_digests`.
7. Checks `node_selector` against `/etc/cyberd/node-labels.env`.

---

## OCI uPatch trees (`shirudo-upatch-tree/1`)

Used for **Full Shirudo** nodes pulling `.bee` upatch trees from an OCI Distribution v2 registry
(in-process pure Go — no external builder service).

- **Schema**: `shirudo-upatch-tree/1` (`UpatchTreeManifest`, dual-signed).
- **Fields**: `authority_id`, `org_id`, `tree_id`, monotonic `tree_seq`, `issued_at`, `key_id`, `operation` (`op: "upsert"|"delete"`, `policy_id`, `policy_name`, **`kind` as `shirudo.*` wire kind**, `base_package`, `artifact_digest`, `files`, `selector_labels`), and `active_digests`.
- **Wire kind rule**: canonical DB/UI kinds (`firewall`, `sandbox`, `shield`, `watch`) are mapped back to `shirudo.<kind>` in OCI manifests (`shirudo.revoke` on asset revocation).
- **Tags pushed**: `seq-<N>` and `latest` via `POST /v2/<repo>/blobs/uploads/` + `PUT` empty config `{}` + manifest layer.
- **Plain HTTP guard**: OCI push rejects plain `http://` to non-loopback registries unless `PTAAS_SHIRUDO_OCI_INSECURE_HTTP=1` is explicitly set (lab/dev only).

---

## Full Shirudo TPM 2.0 onboarding & keepalives

Full Shirudo assumes a pre-built Shirudo VM image — the installer **never** edits `/etc/default/grub`
or flashes kernels.

### Preflight blockers (exit code `3` before burning `she_...`)
- Missing TPM 2.0 device (`/dev/tpmrm0`, unless `--lab-swtpm` is passed for QEMU/swtpm labs).
- Conflicting BPF stacks detected: `cilium`, `tetragon`, `falco`, `bpftrace`, `kdump`.

### Attestation & keepalive PCR mask rule (easy to confuse!)
- **Enrollment attestation (`POST /api/ptaas/defence/assets/{id}/shirudo/attest` or MCP `defence_shirudo_complete_enrollment`)**:
  - Offline verification of `shirudo attest --nonce=<hex>` TPM 2.0 quote **requires a non-empty PCR mask** (measured boot verification).
- **Runtime OTLP keepalives (`POST /api/ptaas/defence/shirudo/v1/logs`, `Bearer shk_...`)**:
  - `shirudo.keepalive/1` TPM quote **requires an empty PCR mask** and strictly monotonic `reset_count` / `clock`.

---

## 90-second dead-man's switch & bundle quarantine

Every policy apply on `cyberd` runs inside a crash-proof 2-phase transaction (`DeadManDeadline = 90s`):

1. **`Begin`**: snapshots current eBPF hooks/maps (`ebpfmgr.Snapshot`) and nftables (`nft list table inet helix_cyberd`), writes `/run/cyberd/pending-confirm.json`, arms 90s timer.
2. **`Apply`**: loads/swaps eBPF programs via `link.Update` (or attach-new-before-detach-old) and atomically replaces `table inet helix_cyberd`.
3. **`SelfCheck`** (local checks MUST pass before calling portal):
   - TCP dials `127.0.0.1:<sshPort>` for every auto-detected `sshd` port (unless `require_ssh_reachable: false`).
   - On Kubernetes (`KUBERNETES_SERVICE_HOST` set): checks `http://127.0.0.1:10248/healthz` (if listening) AND TCP dials `$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT`.
   - Posts signed Ed25519 heartbeat (`POST /api/ptaas/defence/shirudo/v1/heartbeat`) with `confirm_policy_seq` and requires HTTP `2xx`.
4. **`Confirm`**: deletes `/run/cyberd/pending-confirm.json`, then runs parallel multi-netns `SOCK_DESTROY` (5s timeout) to sever violating live connections.

### What happens on failure
- If Apply fails, SelfCheck fails, 90s expires, or the daemon crashes (recovered on restart or by `cyberd-watchdog.timer` every 30s):
  - `cyberd` restores prior eBPF + nftables snapshots (**preserving passive `flow_map`**).
  - Appends the bundle SHA-256 to `/var/lib/cyberd/quarantine.jsonl` so the bad bundle never apply-loops.
  - Reports `rolled_back_seq` + `rollback_reason` on the next heartbeat.
- **Manual emergency rollback on a host**:
  ```bash
  sudo cyberd rollback --force
  ```

---

## Backend configuration env vars

Declared centrally in `ptaas/cfg/config.go`:

| Env var | Default | Purpose |
|---|---|---|
| `PTAAS_CYBERD_RELEASE_DIR` | `/app/releases` | Directory holding `cyberd-linux-amd64` & `cyberd-linux-arm64` served by `/defence/cyberd/v1/releases/{arch}` |
| `PTAAS_CREDENTIAL_KEY` | *(required)* | 32-byte base64 AES-256-GCM key sealing asset creds, signing keys & canaries (**never rotate casually — orphans sealed secrets**) |
| `PTAAS_DEFENCE_BUCKET` | artifacts bucket | GCS bucket holding all Defence telemetry as Parquet (flows, events, enforcement & host metrics); nothing on local disk |
| `PTAAS_DEFENCE_SA_KEY` / `PTAAS_DEFENCE_SA_KEY_FILE` | artifacts key | Service-account key with `storage.objectAdmin` on that bucket |
| `PTAAS_DEFENCE_FLUSH_INTERVAL` | `2m` | How often buffered telemetry is written to GCS (also at shutdown) |
| `PTAAS_DEFENCE_READ_CACHE_MB` | `256` | In-memory cache of decoded Parquet objects for reads |
| `PTAAS_DEFENCE_STORAGE_STATS_INTERVAL` | `1h` | Refresh of `ptaas_objstore_stored_bytes` / `_objects` |
| `PTAAS_DEFENCE_METRICS_KEEP_DAYS` | `90` | Enforcement & host metrics retention days |
| `PTAAS_FLOW_RECORD_RETENTION` | `168h` | Connection-stream records retention (1h..8760h) |
| `PTAAS_FLOW_RECORD_MAX_PER_BATCH` | `50000` | Records one `cyberd` flow batch may carry |
| `PTAAS_DEFENCE_METRICS_DIR` | unset | Legacy on-disk location; only read once to import old files into GCS |
| `PTAAS_DEFENCE_INSPECT_CRON` | `*/5 * * * *` | Scheduled host/cloud posture inspections (`"off"` disables) |
| `PTAAS_DEFENCE_METRICS_CRON` | `*/5 * * * *` | 5-min read-only SSH host resource sampling (`"off"` disables) |
| `PTAAS_DEFENCE_GITHUB_CRON` | `*/5 * * * *` | GitHub org CI workflow polling (`"off"` disables) |
| `PTAAS_SHIRUDO_OCI_INSECURE_HTTP` | unset | Set to `1` only in local/lab environments with non-loopback plain HTTP OCI registries |
| `PTAAS_GEOIP_ASN_MMDB`, `PTAAS_GEOIP_CITY_MMDB`, `PTAAS_IPINFO_MMDB`, `PTAAS_TOR_EXIT_LIST` | optional | Local MMDB/list files enriching topology & enforcement event forensics |
| `PTAAS_ABUSEIPDB_API_KEY`, `PTAAS_GREYNOISE_API_KEY` | optional | Optional threat-intel enrichment (remote lookups auto-disabled when `PROD_DATA != ""`) |
