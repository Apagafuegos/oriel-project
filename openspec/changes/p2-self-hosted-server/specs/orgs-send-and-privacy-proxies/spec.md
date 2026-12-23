# Spec Delta

## Purpose
Define zero-knowledge Organizations/Collections sharing, Emergency Access, Bitwarden Send parity, and opt-in privacy-preserving Favicon and HIBP k-anonymity proxies in `oriel-server`.

## ADDED Requirements

### Requirement: Zero-Knowledge Organizations, Collections, and Emergency Access
`oriel-server` SHALL support Organizations and Collections where each Collection Key is wrapped to each member's X-Wing public key and signed with the inviting admin's hybrid `Ed25519 + ML-DSA-65` identity key. `oriel-server` SHALL also support Emergency Access grants with configurable wait periods (e.g., 24h–30d) where the grantor can reject access before timeout and, upon approval/timeout, the server delivers the pre-wrapped X-Wing recovery envelope.

#### Scenario: Collection member receives hybrid-wrapped key without server plaintext access
- **WHEN** an org admin adds a verified member to a Collection and uploads the X-Wing wrapped Collection Key
- **THEN** `oriel-server` stores only the wrapped key and signature, enforces collection RBAC (`read`, `write`, `admin`) on item routes, and never accesses the plaintext Collection Key

### Requirement: Ephemeral End-to-End Encrypted Send
`oriel-server` SHALL provide Bitwarden-parity Send endpoints (`/api/v1/sends`) storing client-encrypted ephemeral text or file payloads with mandatory expiration timestamp, optional `max_access_count`, optional client-derived password verifier, and automatic hard purge upon expiration or exhaustion.

#### Scenario: Send auto-deletes after reaching maximum access count
- **WHEN** a Send configured with `max_access_count = 1` is retrieved once via its share token
- **THEN** `oriel-server` returns the encrypted payload on the first request, atomically deletes the ciphertext and metadata, and returns `404 Not Found` on any subsequent access

### Requirement: SSRF-Hardened Favicon Proxy
`oriel-server` SHALL provide an opt-in `GET /api/v1/icons/{domain}` proxy that resolves DNS first, rejects all loopback, RFC 1918, link-local, metadata, and ULA IPv6 addresses (including across redirect hops), pins the validated IP, caps responses at 128 KB of verified image bytes, and caches results in a local disk LRU cache.

#### Scenario: Favicon proxy blocks SSRF attempt to private network
- **WHEN** a client requests `/api/v1/icons/169.254.169.254` or a domain resolving to `127.0.0.1` or `10.0.0.5`
- **THEN** `oriel-server` MUST reject the request with `400 Bad Request` without opening any outbound connection to private IP space

### Requirement: HIBP K-Anonymity Breach Proxy
`oriel-server` SHALL provide an opt-in `GET /api/v1/breach/range/{prefix5}` proxy that strictly validates a 5-character uppercase hexadecimal SHA-1 prefix and forwards range queries with short-TTL caching so client IP addresses are not exposed directly to Have I Been Pwned.

#### Scenario: Invalid breach prefix is rejected before upstream call
- **WHEN** a client requests `/api/v1/breach/range/ZZZZZ` or a full 40-character hash
- **THEN** `oriel-server` MUST reject the request with `400 Bad Request` without contacting any upstream service
