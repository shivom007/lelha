# Virtual Cloud Aggregator — Production Architecture

## 1) Executive Technical Summary

**Single hardest problem:** sustaining low-latency user-visible reads/writes while every backend provider imposes independent, bursty rate limits; solved by a per-provider weighted-deficit scheduler backed by a local parity cache that treats third-party clouds as eventually-consistent object stores, not primary request paths.

## 2) System Architecture (Control Plane vs Data Plane)

```mermaid
flowchart LR
  subgraph Client
    A[Browser / Desktop FUSE / Mobile SDK]
  end

  subgraph DataPlane[Data Plane]
    G[Ingress API\nresumable upload]
    E[Client-side Encryptor\nAEAD + chunking]
    S[Segmenter + RS Encoder]
    Q[Provider Write Queues\nper-user x per-provider]
    P1[Google Drive Adapter]
    P2[OneDrive Adapter]
    P3[Dropbox Adapter]
    P4[MEGA Adapter]
    R[Read Orchestrator +\nReconstruction Streamer]
    C[Hot Parity Cache\n(short TTL)]
  end

  subgraph ControlPlane[Control Plane]
    M[Metadata API]
    I[(Metadata DB\nPostgreSQL + partitions)]
    K[Key Registry\npublic keys + wrapped DEKs only]
    T[Token/Quota Service\nrate buckets]
    X[Reconciler\nwebhooks + crawlers]
    L[Audit/Abuse Logs]
  end

  A --> G --> E --> S --> Q
  Q --> P1
  Q --> P2
  Q --> P3
  Q --> P4

  A --> R
  R --> C
  R --> P1
  R --> P2
  R --> P3
  R --> P4

  A --> M
  M --> I
  M --> K
  M --> T
  X --> I
  X --> T
  M --> L
```

**Truth location:** inode tree + logical-to-physical chunk map in `Metadata DB` is the source of truth. Provider object stores are replica targets with version attestations (etag/revision/hash), not authoritative index owners.

## 3) The Storage Engine (Hard Part)

### 3.1 Chunking & Erasure Coding

- **Client chunk size:** 8 MiB plaintext chunks (fits browser memory and multi-provider multipart APIs).
- **Post-encryption coding unit:** 80 MiB stripe = 10 data shards x 8 MiB each.
- **Reed–Solomon profile:** **10+4** (14 shards total, tolerates any 4 shard losses/unavailability).
- **Placement policy:**
  - At least 1 shard/provider when all 4 providers are connected.
  - Remaining shards distributed by `available_quota * recent_success_rate / p95_latency` score.
  - Never place >50% shards of a stripe on one provider (anti-correlated failure).
- **Why 10+4 for free-tier economics:**
  - 40% storage overhead is lower than triple replication (200% overhead).
  - Can survive one whole provider outage plus partial throttling on another.
  - Keeps minimum read quorum at 10 shards, letting scheduler skip expensive throttled APIs.

**API disparity handling (MEGA vs Google Drive):**
- Normalize to internal `PutShard`, `GetRange`, `HeadShard`, `DeleteShard` contract.
- Google Drive supports rich revision metadata + resumable upload; MEGA often has different session semantics and less query flexibility.
- Adapters implement provider-specific upload state machines but expose uniform idempotent operations keyed by `shard_digest`.
- For weaker metadata APIs, persist extra verification receipts in our DB (provider file ID + size + cryptographic hash + upload session transcript hash).

### 3.2 Write Path (5 GB video upload)

1. **Auth/session setup:** client obtains ephemeral upload session token and provider capability snapshot.
2. **Key hierarchy creation:**
   - User root keypair (long-lived; private key client-held or HSM-wrapped).
   - Volume Key (VK) wrapped by user public key.
   - File Data Encryption Key (DEK, random 256-bit) wrapped by VK.
3. **Chunk + encrypt:** 5 GB split into 8 MiB chunks; each chunk encrypted client-side via XChaCha20-Poly1305 with nonce derived from `(file_id, chunk_index)`.
4. **Stripe + RS encode:** encrypted chunks grouped into 10 data shards; generate 4 parity shards.
5. **Dispatch:** write scheduler enqueues 14 shard writes with priority `interactive_write` and provider constraints.
6. **Provider upload:** adapters perform resumable multipart uploads; each shard object named by content hash prefix (opaque).
7. **Commit condition:** stripe considered durable when any 10/14 uploads acked **and** at least 3 providers represented.
8. **Metadata commit:** transaction inserts inode version + chunk mappings + wrapped DEK + shard receipts.
9. **Async completion:** lagging shard uploads continue in background to reach target redundancy.
10. **Client ACK:** returned after metadata commit and minimum durability threshold, not full fanout completion.

### 3.3 Read / Reconstruction (Provider B throttled)

- Reader requests byte range.
- Planner maps range -> stripe set.
- For each stripe:
  1. Query token service for live per-provider budget.
  2. Select cheapest set of 10 shards using cost `latency + throttle_penalty + error_rate_penalty`.
  3. If selected provider returns 429/5xx, immediately substitute another shard and continue stream.
  4. RS decode once 10 shards arrive; decrypt chunks; stream onward.
- **Optimization:** keep short-lived reconstructed stripe fragments in hot parity cache to avoid repeated decode under burst reads.

### 3.4 State Reconciliation (Out-of-band move in Google Drive)

Use **bi-directional reconciliation loop**:

1. Consume provider delta/webhook stream (where supported) using saved cursor.
2. For each event: map provider object ID -> known shard receipt.
3. If object moved/renamed but content hash unchanged: update physical locator fields only (no inode mutation).
4. If object missing:
   - mark shard `suspect` with deadline.
   - attempt HEAD retry with exponential backoff.
5. If still missing after deadline and stripe below redundancy target: schedule repair from surviving shards.
6. If event cannot map to known receipt: quarantine as foreign object (do not delete automatically).
7. Nightly full crawl samples N% of objects to detect missed webhook events; mismatches generate reconciliation jobs.

## 4) Zero-Knowledge Security Model

### 4.1 Key Management / Sharing without Re-encryption

- File blob encrypted once with DEK.
- For sharing:
  1. Owner retrieves DEK wrapper (not plaintext file).
  2. Owner client unwraps DEK locally.
  3. Owner client re-wraps same DEK to recipient public key -> `DEK_wrap_recipient`.
  4. Metadata adds recipient access record containing wrapped DEK and ACL.
- Result: no blob rewrite, no re-upload, no server-side plaintext exposure.

### 4.2 Minimum metadata retained (non-zero-knowledge surface)

Must store to operate safely/compliantly:
- Account identifiers and OAuth scopes.
- Object sizes, MIME hints, timestamps, provider object IDs/revisions.
- Cryptographic hashes of encrypted shards (integrity and dedupe checks).
- Access logs: actor, action, time, IP ASN, device fingerprint hash.
- Abuse controls: upload rate anomalies, known-malware ciphertext hash matches (where lawful), complaint/takedown records.

## 5) Provider Rate Limit Strategy (Survival)

### Throttling Queue Algorithm: Hierarchical Weighted Deficit + Deadline

Per user *and* provider, maintain:
- Token bucket (e.g., 10 req/s, burst 20).
- Three priority classes:
  1. `P0_interactive` (save/open user action)
  2. `P1_sync` (foreground sync)
  3. `P2_replication` (background parity repair)

Scheduling tick:
1. Refill bucket.
2. Add class deficits: `P0 += 8`, `P1 += 3`, `P2 += 1`.
3. Select highest `(deficit / estimated_cost)` among ready jobs, but enforce starvation cap: every 30s allow at least one P2 if pending.
4. On 429: cut provider concurrency window, apply jittered backoff, and requeue job preserving class.
5. If bucket empty and job is P0 save:
   - attempt alternate provider placement if stripe constraints permit.
   - otherwise pre-commit local encrypted journal and return "saved, syncing" UX within bounded staleness SLA.

This keeps user-triggered writes responsive while still making eventual durability progress.

## 6) Database Schema (Critical Tables)

```sql
CREATE TABLE volumes (
  volume_id            UUID PRIMARY KEY,
  user_id              UUID NOT NULL,
  name                 TEXT NOT NULL,
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  key_version          INT NOT NULL,
  status               TEXT NOT NULL CHECK (status IN ('active','suspended','deleted')),
  UNIQUE (user_id, name)
);

CREATE TABLE inodes (
  inode_id             UUID PRIMARY KEY,
  volume_id            UUID NOT NULL REFERENCES volumes(volume_id),
  parent_inode_id      UUID NULL REFERENCES inodes(inode_id),
  path_name            TEXT NOT NULL,
  inode_type           TEXT NOT NULL CHECK (inode_type IN ('file','dir','symlink')),
  logical_size_bytes   BIGINT NOT NULL DEFAULT 0,
  content_version      BIGINT NOT NULL DEFAULT 1,
  content_hash         BYTEA NULL,
  dek_wrapped_vk       BYTEA NULL,
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  modified_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  deleted_at           TIMESTAMPTZ NULL,
  UNIQUE (volume_id, parent_inode_id, path_name)
);

CREATE TABLE chunks (
  chunk_id             UUID PRIMARY KEY,
  inode_id             UUID NOT NULL REFERENCES inodes(inode_id),
  stripe_index         BIGINT NOT NULL,
  shard_index          SMALLINT NOT NULL,
  logical_offset       BIGINT NOT NULL,
  cipher_size_bytes    INT NOT NULL,
  rs_k                 SMALLINT NOT NULL,
  rs_m                 SMALLINT NOT NULL,
  provider             TEXT NOT NULL CHECK (provider IN ('gdrive','onedrive','dropbox','mega')),
  provider_object_id   TEXT NOT NULL,
  provider_revision    TEXT NULL,
  shard_hash           BYTEA NOT NULL,
  state                TEXT NOT NULL CHECK (state IN ('pending','durable','suspect','lost')),
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (inode_id, stripe_index, shard_index)
);

CREATE INDEX idx_chunks_inode_offset ON chunks(inode_id, logical_offset);
CREATE INDEX idx_chunks_provider_object ON chunks(provider, provider_object_id);

CREATE TABLE provider_credentials (
  credential_id        UUID PRIMARY KEY,
  user_id              UUID NOT NULL,
  provider             TEXT NOT NULL CHECK (provider IN ('gdrive','onedrive','dropbox','mega')),
  oauth_access_token   BYTEA NOT NULL,
  oauth_refresh_token  BYTEA NOT NULL,
  scopes               TEXT[] NOT NULL,
  expires_at           TIMESTAMPTZ NOT NULL,
  kms_key_id           TEXT NOT NULL,
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (user_id, provider)
);
```

## 7) Cost Estimate & Scaling Math

### Assumptions (first 1,000 users)
- 2 TB logical/user average attached (mostly remote; not copied to our cloud).
- 3% monthly data movement through our relay = 60 TB/user/month logical reads+writes.
- 70% direct-provider transfer, 30% relayed through our edge due to compatibility.

### Monthly infra estimate (order-of-magnitude)
- **Compute (APIs, schedulers, workers):** ~$18k
- **Managed Postgres + replicas + backups:** ~$9k
- **Redis/queueing:** ~$4k
- **Object cache (hot parity fragments, small):** ~$6k
- **Egress (cloud to client for relayed traffic):** ~$22k
- **Observability/security tooling:** ~$6k
- **Total:** **~$65k/month** (~$65/user/month at only 1k users; unsustainably high until relay ratio drops and pricing is premium).

### Scaling breaker at 1M MAU
**First hard failure is metadata-plane IOPS + queue memory pressure**, not raw storage. Specifically:
- Chunk mapping lookups and status transitions dominate write/read amplification.
- Per-user-per-provider rate state explodes cardinality (~4M active buckets + job queues).
- Egress also becomes existential if relay ratio is not aggressively minimized.

## 8) Risk & Honest Odds

### ToS risk (example)
- Product flirts with clauses prohibiting using consumer storage as a backend for unrelated multi-tenant services or excessive automated access patterns.
- **Mitigation:**
  - User-granted OAuth only, no credential sharing.
  - Strict per-user API budget below provider guidance.
  - Offer BYO app registration for enterprise tenants.
  - Fast provider-compliance response path and transparent auditability.

### Brutally honest probability
- **Chance of reaching $10M ARR before hard platform pushback:** **~30%**.
- Why not lower: strong user pain exists.
- Why not higher: dependency on external APIs you do not control, and economics are fragile if relay traffic is high.

## 9) Monetization & GTM

### Pricing model recommendation
Price on **connected accounts + throughput SLA**, not pure logical capacity.

- Logical capacity is mostly someone else’s storage cost; charging solely by TB invites margin collapse.
- Costs correlate with API calls, metadata churn, and relay bandwidth.
- Suggested tiers:
  - Pro: up to 4 accounts, moderate throughput, no enterprise controls.
  - Team: 20–200 accounts pooled, priority scheduler weight, audit exports.
  - Enterprise: BYO OAuth app, dedicated rate partitions, compliance add-ons.

## 10) MVP Roadmap (30/60/90)

### Day 30
- **CLI-only encrypted pipeline demo**:
  - connect Google Drive + Dropbox,
  - upload/download 1 GB file,
  - prove end-to-end client-side encryption + DEK re-wrap sharing,
  - simulate one provider outage and successful RS reconstruction.

### Day 60
- Add metadata service + inode tree + resumable uploads.
- Implement throttling scheduler with P0/P1/P2 classes.
- Introduce reconciliation worker for out-of-band provider changes.

### Day 90
- Limited web UI, observability dashboards, policy controls.
- SLOs: p95 metadata ops <150 ms, successful read under single-provider throttling >99.5%.
- Beta with 50 design partners.

### Feature cut to ship Year 1
**Cut MEGA integration from MVP.**
- Keep API surface provider-agnostic, but ship first with Google Drive + OneDrive + Dropbox.
- Reason: MEGA protocol/operational differences increase adapter complexity and support burden disproportionately early on.
