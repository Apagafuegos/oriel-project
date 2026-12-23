# Spec Delta

## Purpose
Define zero-knowledge authentication, session lifecycle, multi-factor authentication, brute-force defense, and hybrid post-quantum TLS transport for `oriel-server`.

## ADDED Requirements

### Requirement: Hybrid OPAQUE + ML-KEM-768 Authentication Flow
`oriel-server` SHALL expose two-step registration (`/api/v1/auth/register/start`, `/api/v1/auth/register/finish`) and login (`/api/v1/auth/login/start`, `/api/v1/auth/login/finish`) endpoints backed by `oriel-crypto` hybrid `OPAQUE + ML-KEM-768`. The server MUST NEVER accept, store, or log plaintext master passwords or static password hashes.

#### Scenario: Successful zero-knowledge login issues rotating tokens
- **WHEN** a registered user completes the two-step hybrid OPAQUE+ML-KEM-768 handshake and passes any configured MFA challenge
- **THEN** `oriel-server` issues a short-lived signed access token (`<= 15 min` TTL) and a single-use rotating refresh token bound to `device_id`

#### Scenario: Refresh token replay revokes the device session family
- **WHEN** a previously rotated refresh token is presented a second time
- **THEN** `oriel-server` MUST immediately revoke the entire refresh token family for that `device_id`, terminate active WebSocket connections for that session, and record a security audit event

### Requirement: Account-Level MFA and Rate Limiting
`oriel-server` SHALL support account-level second factors via RFC 6238 TOTP (with encrypted backup recovery codes) and WebAuthn/FIDO2 security keys. All authentication endpoints MUST enforce IP + account-bucket sliding-window rate limits with progressive backoff and constant-time response padding on unknown accounts to prevent account enumeration.

#### Scenario: Unknown email does not leak account existence
- **WHEN** an unauthenticated caller initiates `/api/v1/auth/login/start` for a non-existent email address
- **THEN** `oriel-server` returns a deterministic fake OPAQUE evaluation derived from a server-only secret key so response structure and timing are indistinguishable from a real account

### Requirement: Password Proof for Account Changes
Changing the master password, and turning two-step sign-in on or off or renewing its recovery codes, MUST need a proof that the server issues after a new OPAQUE handshake with the current master password. The proof SHALL be valid for at most 5 minutes and only for the user, device and session that it was issued to.

#### Scenario: Stolen access token cannot change the account
- **WHEN** a caller with a valid access token but without a password proof asks for any of these changes
- **THEN** `oriel-server` refuses with `403` and changes nothing

### Requirement: Master Password Change
`oriel-server` SHALL replace the OPAQUE record, the KDF parameters and the account wrap in one transaction. The vault key stays the same. The change MUST end every other session and sign out every other device at once, and SHALL issue new tokens to the device that made it.

#### Scenario: Other devices are signed out
- **WHEN** a user changes the master password on one of two devices
- **THEN** the access and refresh tokens of the other device stop working at once, its WebSocket closes, and a sign-in with the old password fails

### Requirement: Two-Step Sign-In Enrollment
`oriel-server` SHALL turn on TOTP only after the user has typed a valid code for the new secret, SHALL store the secret encrypted with a key outside the database, and SHALL return 10 single-use recovery codes once, keeping only their hashes. A time step that was used MUST NOT be accepted again.

#### Scenario: A code cannot be used twice
- **WHEN** a TOTP code or a recovery code that has completed a sign-in is presented again
- **THEN** `oriel-server` refuses it

### Requirement: Device List and Remote Sign-Out
`oriel-server` SHALL list the devices that can still renew their session, and SHALL let the user sign out each of them. Access tokens MUST be checked against the state of the device and the account, so that signing out has an immediate effect.

#### Scenario: Signed-out device
- **WHEN** a user signs out a device that is online
- **THEN** its next request gets `401`, its WebSocket closes, and renewing its tokens is refused with the reason `device_revoked`

### Requirement: Optional Registration
An operator SHALL be able to close registration (`ORIEL_REGISTRATION_ENABLED=false`) without an effect on existing accounts.

#### Scenario: Closed registration
- **WHEN** somebody tries to create an account while registration is closed
- **THEN** `oriel-server` refuses with `403` and the reason `registration_closed`

### Requirement: Post-Quantum Hybrid TLS 1.3 Termination
When TLS is enabled natively on `oriel-server` (direct exposure without an external reverse proxy), `oriel-server` SHALL terminate TLS 1.3 via `rustls` with the `aws-lc-rs` crypto provider advertising hybrid post-quantum key exchange (`X25519MLKEM768`) as first preference alongside classical `X25519`, and MUST reject TLS versions below 1.3.

#### Scenario: PQ-capable client negotiates hybrid TLS
- **WHEN** a modern browser or Rust client connects to `oriel-server` with native TLS enabled
- **THEN** the TLS 1.3 handshake negotiates `X25519MLKEM768` and rejects any TLS 1.2 downgrade attempt
