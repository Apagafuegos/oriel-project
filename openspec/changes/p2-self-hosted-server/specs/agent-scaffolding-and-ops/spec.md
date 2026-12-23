# Spec Delta

## Purpose
Define the agent principal/policy/audit scaffolding endpoints, SQLite/PostgreSQL dual database support, static binary and minimal Docker packaging, and observability for `oriel-server`.

## ADDED Requirements

### Requirement: Agent Principal and Revocation Scaffolding
`oriel-server` SHALL expose Day-1 endpoints under `/api/v1/agents/*` allowing account owners to register/revoke AI agent principals bound to hybrid `Ed25519 + ML-DSA-65` public keys, store client-encrypted capability policy blobs, and query a signed Grant Revocation List (GRL).

#### Scenario: Revoked agent principal is reflected in GRL immediately
- **WHEN** a user revokes an agent principal or grant via `/api/v1/agents/revocations`
- **THEN** `oriel-server` updates the signed revocation cursor and pushes a real-time WebSocket `{type: "agent_revoked"}` event to connected desktop and agent clients within 250 ms

### Requirement: Metadata-Only Agent Audit Log Scaffolding
`oriel-server` SHALL expose append-only, SHA-512 hash-chained agent audit endpoints (`/api/v1/agents/audit`) storing strictly metadata (`principal_id`, `pk_ref`, `operation`, `target_host`, `decision`, `redaction_count`, `timestamp`) and rejecting malformed payloads or fields outside the strict metadata schema.

#### Scenario: Audit endpoint rejects unexpected raw payload fields
- **WHEN** a client posts an audit entry containing disallowed extra fields or oversize strings
- **THEN** `oriel-server` rejects the request with `400 Bad Request` and preserves hash-chain integrity

### Requirement: Dual SQLite/PostgreSQL Support and Zero-Dependency Self-Hosting
`oriel-server` SHALL support embedded SQLite (WAL mode, `busy_timeout`, `foreign_keys = ON`, automatic schema migrations on boot) as its default zero-dependency database and PostgreSQL 16+ via `ORIEL_DATABASE_URL` with identical repository trait semantics and integration test coverage.

#### Scenario: Single-binary zero-config startup
- **WHEN** an operator runs `./oriel-server` or `docker compose up` with only a mounted `/data` volume
- **THEN** `oriel-server` initializes SQLite in `/data/pk.db`, runs migrations, reaches `/readyz` healthy in `< 100 ms`, and serves traffic with `< 40 MB` idle RSS

### Requirement: Backups and Restore
With SQLite, `oriel-server` SHALL back up the database and its key files on a schedule (daily by default, keeping the newest 14) and on demand with `oriel-server backup`, also while it is serving traffic. `oriel-server restore <folder>` SHALL check a backup before it replaces anything, MUST refuse while the server is running, and SHALL keep the data from before. With PostgreSQL, the key files are backed up and the database is left to `pg_dump`.

#### Scenario: Restore after losing the database
- **WHEN** the operator stops the server, runs `oriel-server restore` with a backup and starts it again
- **THEN** every account and item of that backup is there, and the same master passwords and second factors work

#### Scenario: Damaged backup
- **WHEN** a file of the backup is missing or was changed
- **THEN** the restore fails and the current data stays as it is

### Requirement: Minimal Packaging, Observability, and Strict Log Scrubbing
`oriel-server` SHALL publish reproducible static binaries (`x86_64` and `aarch64` Linux, macOS, Windows), a distroless/scratch Docker image (`< 25 MB` compressed) running as a non-root UID, `docker-compose.yml`, OpenAPI 3.1 JSON export, `/healthz`, `/readyz`, and Prometheus `/metrics`. Structured JSON logs (`tracing`) MUST NEVER emit `Authorization` headers, cookies, OPAQUE messages, refresh tokens, or ciphertext blobs.

#### Scenario: Server meets concurrency and memory target
- **WHEN** a load test maintains 1,000 concurrent authenticated WebSocket sync sessions while executing 100 vault writes/second
- **THEN** `oriel-server` maintains p99 write latency `< 50 ms` and resident memory `< 150 MB` with zero panics or dropped notifications
