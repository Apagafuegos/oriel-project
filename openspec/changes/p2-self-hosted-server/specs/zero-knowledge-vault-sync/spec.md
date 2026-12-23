# Spec Delta

## Purpose
Define zero-knowledge vault ciphertext storage, monotonic revision delta sync, real-time WebSocket push, mobile wake-up notifications, and chunked encrypted attachment storage in `oriel-server`.

## ADDED Requirements

### Requirement: Zero-Knowledge Vault CRUD with Optimistic Concurrency
`oriel-server` SHALL store vault items, folders, tags, and metadata strictly as opaque client-encrypted `CipherEnvelope` blobs plus minimal routing metadata (`item_id`, `owner_id`, `collection_id`, `revision_id`, `deleted_at`, `schema_version`). Every mutation MUST increment a per-vault monotonic `revision_id` and require `expected_revision` so stale writes return `409 Conflict` with the latest server ciphertext rather than overwriting newer edits.

#### Scenario: Stale client update receives conflict instead of silent overwrite
- **WHEN** Client A submits an update for `item_id` with `expected_revision = 4` after Client B has already committed `revision_id = 5`
- **THEN** `oriel-server` rejects the write with HTTP `409 Conflict` containing the current revision `5` envelope so Client A's `oriel-store` creates a conflict copy

### Requirement: Monotonic Delta Sync and Real-Time WebSocket Push
`oriel-server` SHALL expose `GET /api/v1/sync?since=<revision_id>` returning only envelopes changed after `since`, plus `POST /api/v1/sync/ws-ticket` (issuing a single-use 30 s opaque ticket bound to `device_id` for browser WebSocket authentication) and `GET /api/v1/sync/ws` pushing `{type: "vault_changed", revision_id}` frames within `<= 250 ms` of any committed write (with optional opaque UnifiedPush/FCM mobile wake-up pings).

#### Scenario: Browser extension connects to live sync using single-use ticket
- **WHEN** `oriel-extension` calls authenticated `POST /api/v1/sync/ws-ticket` and opens `GET /api/v1/sync/ws?ticket=<opaque_ticket>` without custom headers, and `oriel-desktop` commits a new login
- **THEN** `oriel-server` consumes the single-use ticket (rejecting any replay), delivers `{type: "vault_changed", revision_id}` within 250 ms, and never logs or exposes Bearer access tokens in query strings

### Requirement: Chunked Encrypted Attachment Storage
`oriel-server` SHALL support uploading and downloading client-encrypted file attachments (default max size 100 MB per file, configurable) using chunked streaming with SHA-256 integrity verification, backed by a pluggable `BlobStore` trait supporting local filesystem storage (default) and S3-compatible object storage.

#### Scenario: Encrypted attachment upload and integrity-checked download
- **WHEN** a client uploads a 25 MB client-encrypted attachment in chunks and another device downloads it
- **THEN** `oriel-server` streams the opaque bytes without buffering the whole file in RAM, enforces per-user quota limits, and rejects corrupted chunks with HTTP `400`
