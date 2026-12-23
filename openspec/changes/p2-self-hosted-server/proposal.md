# Proposal

## Why

Oriel (`oriel`) must run anywhere a user wants to self-host — as a single lightweight binary on a bare Linux/macOS/Windows server, as a systemd daemon, or inside a minimal Docker container — without sacrificing security, sync speed, or Bitwarden feature parity. Existing self-hosted stacks often require heavy runtimes or compromise on modern post-quantum transport, zero-knowledge authentication, or future AI agent governance.

## What Changes

Introduce the **`oriel-server`** repository (Priority 2, owned by Backend Master `antigravity/gemini-4-neon`): a high-performance, zero-knowledge Rust server built on `axum`, `tokio`, `sqlx`, and `rustls` (`aws-lc-rs`) consuming `oriel-core`:
- Zero-knowledge hybrid `OPAQUE + ML-KEM-768` registration/login, rotating session tokens, account MFA (TOTP + WebAuthn), and hybrid post-quantum TLS 1.3 (`X25519MLKEM768`).
- Dual-database engine: embedded SQLite (WAL mode, zero external dependencies) by default, and PostgreSQL 16+ for multi-user/HA deployments.
- Monotonic revision-based delta sync, real-time WebSocket push notifications (carrying opaque revision numbers only), optional UnifiedPush/FCM mobile wake-up pings, and chunked encrypted attachment storage (local FS or S3-compatible).
- Bitwarden-parity collaboration & utility features: Organizations & Collections (hybrid X-Wing group key wrapping), Emergency Access, ephemeral E2E Send, plus opt-in privacy-preserving Favicon and HIBP k-anonymity proxies.
- **Agent Integration Scaffolding (developed early, consumed in Priority 7)**: agent principal registration (`Ed25519 + ML-DSA-65`), capability policy storage, grant revocation list, and immutable audit log endpoints.
- Operational packaging: single static binary, `<25 MB` distroless Docker image, `docker-compose.yml`, OpenAPI 3.1 contract export, `/healthz`, `/readyz`, and Prometheus `/metrics`.

**Out of scope / deferred:** Web admin UI SPA (CLI/env config first; optional minimal admin UI in v1.1), client apps (`p4`–`p6`), and agent blind proxy execution runtime (`p7-agent-blind-secrets`).

## Capabilities

### New Capabilities
- `auth-and-pq-transport`: Hybrid OPAQUE+ML-KEM-768 authentication, MFA, rotating session tokens, brute-force protection, and post-quantum TLS 1.3 transport.
- `zero-knowledge-vault-sync`: Opaque vault item/folder CRUD, monotonic delta sync, WebSocket real-time push, mobile wake-up hooks, and chunked encrypted attachment storage.
- `orgs-send-and-privacy-proxies`: Zero-knowledge Organizations/Collections/Emergency Access, Bitwarden Send parity, SSRF-hardened Favicon proxy, and HIBP k-anonymity proxy.
- `agent-scaffolding-and-ops`: Agent principal/policy/revocation/audit endpoints, SQLite/PostgreSQL dual backend, single-binary + `<25 MB` Docker packaging, and observability.

### Modified Capabilities

## Impact

- Target repository: **`oriel-server`** (new independent Rust repository).
- Depends on `oriel-core` (`oriel-crypto`, `oriel-domain`).
- Publishes versioned OpenAPI 3.1 schema, static binaries, and OCI Docker images consumed by all clients (`oriel-extension`, `oriel-desktop`, `oriel-mobile-android`, `oriel-apple`, `oriel-agent`).
