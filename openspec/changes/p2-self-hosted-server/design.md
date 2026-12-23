# Design

## Context

`oriel-server` is the Priority-2 independent Rust repository delivering the self-hosted zero-knowledge backend for Oriel (`oriel`). It consumes `oriel-core` (`oriel-crypto`, `oriel-domain`) as a pinned dependency and exposes a versioned REST + WebSocket API (`/api/v1/*`) plus an exported OpenAPI 3.1 contract.

```text
oriel-server/
├── Cargo.toml
├── Dockerfile                  # multi-stage musl/glibc builder -> distroless/scratch (<25 MB)
├── docker-compose.yml          # turnkey self-hosted stack
├── migrations/
│   ├── sqlite/                 # SQLite WAL migrations
│   └── postgres/               # PostgreSQL 16+ migrations
├── src/
│   ├── main.rs                 # CLI/env config, graceful shutdown, TLS/HTTP listener
│   ├── config.rs               # typed env/TOML config (ORIEL_*)
│   ├── db/                     # Repository traits + SqliteRepo + PostgresRepo
│   ├── blob/                   # BlobStore trait + FsBlobStore + S3BlobStore
│   ├── auth/                   # OPAQUE+ML-KEM-768 handlers, PASETO/JWT, MFA, rate limits
│   ├── vault/                  # CRUD, revision delta sync, conflict handling, attachments
│   ├── ws/                     # WebSocket hub (dashmap/broadcast) + UnifiedPush/FCM
│   ├── orgs/                   # Organizations, Collections, Emergency Access, Send
│   ├── proxy/                  # SSRF-hardened Favicon proxy + HIBP k-anonymity proxy
│   ├── agents/                 # Agent principal, policy, GRL, audit log scaffolding
│   └── telemetry.rs            # tracing scrubber, /healthz, /readyz, Prometheus /metrics
└── tests/                      # dual-DB integration tests + load harness
```

## Goals / Non-Goals

**Goals:**
- Single-binary and `<25 MB` Docker self-hosting with zero external dependencies required by default (embedded SQLite WAL) and seamless PostgreSQL scale-out.
- Strict zero-knowledge server invariant: a full server DB + disk compromise yields zero plaintext passwords, vault metadata, or offline pre-computable hashes.
- Fast delta sync + sub-250 ms WebSocket push across desktop, browser, and mobile clients.
- Agent principal, revocation, and audit scaffolding built cleanly into the database and API from Day 1 so Priority 7 plugs in without breaking migrations.

**Non-Goals:**
- Server-side search or server-side decryption (all search/filtering happens client-side inside `oriel-core` / `oriel-store`).
- Hosting a heavy web vault SPA inside `oriel-server` in Phase 2 (clients are Extension, GPUI Desktop, Mobile, CLI).

## Decisions

### 1. Rust + Axum + SQLx (SQLite Default, PostgreSQL Optional)
- `axum` 0.8 + `tokio` + `tower-http` gives minimal memory footprint (`<40 MB` idle), predictable tail latencies, and native `rustls` (`aws-lc-rs`) hybrid PQ TLS (`X25519MLKEM768`).
- `sqlx` repository traits implemented over both SQLite (WAL, `synchronous = NORMAL`, single writer pool + concurrent readers) and PostgreSQL 16+ give home-lab self-hosters zero-config startup while supporting teams on Postgres.

### 2. Token Architecture (PASETO v4 / Ed25519 + Opaque Rotating Refresh)
- Short-lived access tokens (`15 min` TTL, signed with server Ed25519 key). Each request also checks by primary key that the device and the account's `auth_epoch` are still valid. Without that query, a device that was signed out could read and write for up to 15 minutes.
- Account changes need a password proof: a signed token of 5 minutes that follows a new OPAQUE handshake.
- Refresh tokens stored hashed (`SHA-256`) in DB with `(family_id, device_id, generation)` so reuse immediately revokes the entire family and disconnects WebSockets.

### 2a. What a Password Change Does Not Do
- The vault key is wrapped again but not replaced. Somebody who had both the old password and a copy of the old server data can still open that copy. Replacing the vault key needs every item to be encrypted again and is not part of this change.

### 3. Monotonic Per-Vault Revision Sync
- Every write acquires a transaction incrementing `vault_revisions(owner_id)` atomically and assigns the new `revision_id` to the modified item/folder/collection.
- Clients pass `?since=<last_revision_id>` to receive exact deltas, eliminating full-vault re-downloads on every sync.

### 4. SSRF-Hardened Privacy Proxies
- The Favicon proxy resolves DNS first, validates EVERY resolved IP against a strict deny-list (`0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, `fc00::/7`, `fe80::/10`, IPv4-mapped IPv6), pins the validated `SocketAddr` directly into `reqwest` (preventing DNS rebinding!), caps redirects at 3 (re-validating each hop), enforces a 3 s timeout and 128 KB max body, and validates magic image bytes.

### 5. Agent Scaffolding Boundary
- `oriel-server` never evaluates secret values or runs MCP tools. It stores only agent public keys, encrypted policy blobs, signed revocations, and metadata-only hash-chained audit logs, broadcasting `agent_revoked` over WebSocket so local desktop/agent processes enforce revocations immediately.

## Risks / Trade-offs

- **SQLite Write Contention Under Heavy Org Usage:** SQLite allows one writer at a time. *Mitigation:* WAL mode + short transactions + explicit documentation recommending PostgreSQL when exceeding ~50 concurrent active users.
- **Dual-DB Migration Maintenance:** Maintaining both SQLite and PostgreSQL migrations risks schema drift. *Mitigation:* Shared repository contract integration test suite runs in CI against BOTH SQLite and PostgreSQL on every PR.
- **Native TLS vs Reverse Proxy (Caddy/Traefik/Nginx):** Many self-hosters terminate TLS at a reverse proxy. *Mitigation:* Native PQ TLS is first-class, while trusted-proxy mode (`ORIEL_TRUSTED_PROXIES`) cleanly handles `X-Forwarded-For` without spoofing.
