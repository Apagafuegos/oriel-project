# Spec Delta

## Purpose
Define zero-knowledge authentication, session lifecycle, multi-factor authentication, brute-force defense, and hybrid post-quantum TLS transport for `pk-server`.

## ADDED Requirements

### Requirement: Hybrid OPAQUE + ML-KEM-768 Authentication Flow
`pk-server` SHALL expose two-step registration (`/api/v1/auth/register/start`, `/api/v1/auth/register/finish`) and login (`/api/v1/auth/login/start`, `/api/v1/auth/login/finish`) endpoints backed by `pk-crypto` hybrid `OPAQUE + ML-KEM-768`. The server MUST NEVER accept, store, or log plaintext master passwords or static password hashes.

#### Scenario: Successful zero-knowledge login issues rotating tokens
- **WHEN** a registered user completes the two-step hybrid OPAQUE+ML-KEM-768 handshake and passes any configured MFA challenge
- **THEN** `pk-server` issues a short-lived signed access token (`<= 15 min` TTL) and a single-use rotating refresh token bound to `device_id`

#### Scenario: Refresh token replay revokes the device session family
- **WHEN** a previously rotated refresh token is presented a second time
- **THEN** `pk-server` MUST immediately revoke the entire refresh token family for that `device_id`, terminate active WebSocket connections for that session, and record a security audit event

### Requirement: Account-Level MFA and Rate Limiting
`pk-server` SHALL support account-level second factors via RFC 6238 TOTP (with encrypted backup recovery codes) and WebAuthn/FIDO2 security keys. All authentication endpoints MUST enforce IP + account-bucket sliding-window rate limits with progressive backoff and constant-time response padding on unknown accounts to prevent account enumeration.

#### Scenario: Unknown email does not leak account existence
- **WHEN** an unauthenticated caller initiates `/api/v1/auth/login/start` for a non-existent email address
- **THEN** `pk-server` returns a deterministic fake OPAQUE evaluation derived from a server-only secret key so response structure and timing are indistinguishable from a real account

### Requirement: Post-Quantum Hybrid TLS 1.3 Termination
When TLS is enabled natively on `pk-server` (direct exposure without an external reverse proxy), `pk-server` SHALL terminate TLS 1.3 via `rustls` with the `aws-lc-rs` crypto provider advertising hybrid post-quantum key exchange (`X25519MLKEM768`) as first preference alongside classical `X25519`, and MUST reject TLS versions below 1.3.

#### Scenario: PQ-capable client negotiates hybrid TLS
- **WHEN** a modern browser or Rust client connects to `pk-server` with native TLS enabled
- **THEN** the TLS 1.3 handshake negotiates `X25519MLKEM768` and rejects any TLS 1.2 downgrade attempt
