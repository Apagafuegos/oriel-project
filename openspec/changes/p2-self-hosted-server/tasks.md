# Tasks

> **Delegation Rule:** Backend Master (`antigravity/gemini-4-neon`) implements all `[MASTER-ONLY]` tasks directly and delegates `[DELEGATE: pi-deepseek]` tasks to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`. **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`

## 1. Server Core, Config, Dual-DB & PQ TLS

- [ ] 1.1 [MASTER-ONLY] Initialize `oriel-server` repo, Axum + Tokio + `tower-http` skeleton, typed `PK_*` config, `rustls` (`aws-lc-rs`) hybrid PQ TLS 1.3 (`X25519MLKEM768`) listener, and tracing log scrubber. Verify: `cargo test && cargo clippy -- -D warnings`.
- [ ] 1.2 [DELEGATE: pi-deepseek] Author SQLite (WAL) and PostgreSQL 16+ schema migrations (`users`, `devices`, `refresh_tokens`, `vault_items`, `folders`, `attachments`, `organizations`, `collections`, `sends`, `emergency_access`, `agent_principals`, `agent_revocations`, `audit_events`) and repository trait definitions. Verify: `cargo test -- db_migrations`.
- [ ] 1.3 [DELEGATE: pi-deepseek] Implement `SqliteRepo` and `PostgresRepo` with a shared contract test suite verifying identical behavior across both backends. Verify: `cargo test -- repo_contract`.

## 2. Zero-Knowledge Auth, MFA & Session Security

- [ ] 2.1 [MASTER-ONLY] Implement hybrid `OPAQUE + ML-KEM-768` registration/login endpoints with non-enumerable fake-record padding for unknown emails, short-lived signed access tokens, and rotating refresh token family revocation. Verify: `cargo test -- auth`.
- [ ] 2.2 [MASTER-ONLY] Implement account MFA (TOTP + recovery codes + WebAuthn FIDO2 server verification) and sliding-window IP/account rate limiting middleware. Verify: `cargo test -- mfa rate_limit`.

- [x] 2.3 [MASTER-ONLY] Implement account changes: password proof, master password change, two-step enrollment with recovery codes, device list and sign-out, optional registration. Verify: `cargo test --test account --test auth_opaque --test mfa` with `ORIEL_TEST_POSTGRES_URL` set.
  > Note: WebAuthn as a second factor has server-side verification only. Nobody can enroll a key yet.
- [x] 2.4 [MASTER-ONLY] Implement scheduled backups, `oriel-server backup` and `oriel-server restore`. Verify: `cargo test --test backup`.

## 3. Vault Sync, WebSocket Push & Encrypted Attachments

- [ ] 3.1 [DELEGATE: pi-deepseek] Implement zero-knowledge vault item/folder CRUD routes with monotonic `revision_id`, `expected_revision` optimistic concurrency (`409 Conflict`), soft-delete trash (30-day purge job), and paginated `/api/v1/sync?since=`. Verify: `cargo test -- vault sync`.
- [ ] 3.2 [DELEGATE: pi-deepseek] Implement `POST /api/v1/sync/ws-ticket` (single-use 30 s device-bound ticket for browser WebSockets) and authenticated `/api/v1/sync/ws` WebSocket hub pushing opaque `{type: "vault_changed", revision_id}` notifications plus pluggable UnifiedPush/FCM wake-up dispatcher. Verify: `cargo test -- ws`.
- [ ] 3.3 [DELEGATE: pi-deepseek] Implement `BlobStore` trait (`FsBlobStore` + `S3BlobStore`), chunked streaming encrypted attachment upload/download routes, SHA-256 verification, and per-user quota checks. Verify: `cargo test -- attachments`.

## 4. Organizations, Send & Privacy Proxies

- [ ] 4.1 [MASTER-ONLY] Implement Organizations, Collections (hybrid X-Wing wrapped Collection Keys + hybrid admin signature checks + RBAC enforcement), and Emergency Access wait-period state machine. Verify: `cargo test -- orgs emergency`.
- [ ] 4.2 [DELEGATE: pi-deepseek] Implement Bitwarden-parity ephemeral `/api/v1/sends` endpoints (expiry, atomic `max_access_count` purge, optional client verifier). Verify: `cargo test -- sends`.
- [ ] 4.3 [MASTER-ONLY] Implement SSRF-hardened `/api/v1/icons/{domain}` proxy (DNS-pinned private IP deny-list, redirect hop validation, 128 KB cap, LRU cache) and `/api/v1/breach/range/{prefix5}` HIBP k-anonymity proxy. Verify: `cargo test -- proxy ssrf`.

## 5. Agent Scaffolding, Packaging & Load Verification

- [ ] 5.1 [MASTER-ONLY] Implement `/api/v1/agents/*` scaffolding (agent principal registration with hybrid keys, encrypted policy storage, signed GRL + WebSocket `agent_revoked` push, hash-chained metadata-only audit log endpoints). Verify: `cargo test -- agents`.
- [ ] 5.2 [DELEGATE: pi-deepseek] Add `/healthz`, `/readyz`, Prometheus `/metrics`, OpenAPI 3.1 generator (`utoipa`), multi-stage distroless `Dockerfile` (`<25 MB`), `docker-compose.yml`, and systemd unit file. Verify: `docker build -t oriel-server:test . && docker image inspect oriel-server:test --format '{{.Size}}'`.
- [ ] 5.3 [DELEGATE: pi-deepseek] Build automated load test harness validating `<100 ms` SQLite boot, 1,000 concurrent WebSocket sessions, 100 writes/s at p99 `<50 ms`, and `<150 MB` RSS. Verify: `cargo test --release --test load_bench -- --ignored`.
