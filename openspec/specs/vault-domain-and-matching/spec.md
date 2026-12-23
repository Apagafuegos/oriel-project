# vault-domain-and-matching Specification

## Purpose
Define the Bitwarden-parity vault domain models, URI/PSL matching engine, WebAuthn passkey authenticator, TOTP/generator/strength utilities, Bitwarden importer, and agent capability primitives in `oriel-domain`.

## Requirements

### Requirement: Complete Bitwarden-Parity Vault Item Schema
`oriel-domain` SHALL model all Bitwarden item types plus native developer types with explicit `schema_version`: `Login` (username, password, URIs, TOTP, `fido2Credentials`, password history), `ApiKey` (service, key/token, secret, endpoint, bound domains, expiry), `PaymentCard`, `Identity`, `SecureNote`, and `SshKey` (ed25519/ecdsa/rsa, fingerprint, passphrase, allowed hosts).

#### Scenario: Round-trip serialization of all vault item variants
- **WHEN** every vault item variant (including multiple URIs, passkey credentials, SSH keys, and API keys) is serialized, encrypted via `oriel-crypto`, and decrypted back
- **THEN** all fields match the original struct losslessly and unknown future JSON fields are preserved in an extension map rather than silently dropped

### Requirement: Cross-Cutting Vault Metadata and Organization Entities
Every vault item SHALL support `CustomFields` (`text`, `hidden`, `boolean`, `linked`), encrypted `Attachments` (metadata + per-attachment DEK), `Folders`, `Collections`, `Tags`, `Favorite`, `RepromptMasterPassword`, 30-day soft-delete `Trash`, and ephemeral E2E `Send` records.

#### Scenario: Soft-deleted item retains metadata until purge
- **WHEN** an item with custom fields, tags, and an attachment is moved to Trash
- **THEN** `deleted_at` is recorded while preserving all encrypted fields and attachment references for restoration within 30 days

### Requirement: Deterministic URI Matching and Public Suffix List Engine
`oriel-domain` SHALL bundle the Public Suffix List (PSL, including private domains such as `github.io`) and expose `registrable_domain(host)` and `match_uris(url, item_uris, default_rule, equivalent_domains)` supporting all six Bitwarden rules: `BaseDomain` (default), `Host`, `StartsWith`, `Exact`, `Regex` (bounded non-backtracking regex engine to prevent ReDoS), and `Never`, plus `androidapp://` package URIs and built-in/custom equivalent domains.

#### Scenario: Private PSL domains do not cross-match tenants
- **WHEN** a login is saved for `https://alice.github.io` with `BaseDomain` matching and the user visits `https://bob.github.io`
- **THEN** `match_uris` MUST return no match because `github.io` is a private public suffix

#### Scenario: Scheme downgrade and subdomain metadata reporting
- **WHEN** a credential saved for `https://login.example.com` is matched against `http://login.example.com` or `https://app.example.com`
- **THEN** `match_uris` flags `scheme_downgrade = true` on `http://` (so clients refuse automatic fill) and `exact_host_match = false` on `app.example.com` (so clients display a subdomain hint)

### Requirement: Synced WebAuthn Passkey Authenticator Core
`oriel-domain` SHALL implement FIDO2/WebAuthn credential creation (`webauthn_create`) and assertion (`webauthn_get`) supporting `ES256` (P-256) and `EdDSA` (Ed25519), strict `rpId` validation against origin + PSL, CBOR-encoded `authenticatorData` with `UP | BE | BS` flags plus an explicit `user_verified: bool` input controlling the `UV` bit, `signCount = 0` for synced passkeys, and `attestation: "none"`.

#### Scenario: Passkey registration and assertion verification
- **WHEN** `webauthn_create` creates a passkey with `user_verified = true` for `rpId = "example.com"` and `origin = "https://auth.example.com"` and `webauthn_get` signs a challenge with `user_verified = true`
- **THEN** a standard WebAuthn relying-party verifier validates both the attestation object and the assertion signature with the `UV` bit set

#### Scenario: Unverified passkey assertion never sets UV bit
- **WHEN** a caller invokes `webauthn_get` with `user_verified = false` (e.g., `userVerification: "discouraged"` without active UV)
- **THEN** `authenticatorData` MUST clear the `UV` bit so relying parties are never misled about user verification

#### Scenario: Invalid rpId is rejected
- **WHEN** a caller requests `webauthn_get` with `rpId = "co.uk"` or `rpId = "other.com"` for `origin = "https://example.co.uk"`
- **THEN** `webauthn_get` MUST reject the request with `InvalidRpId` before accessing any private key

### Requirement: TOTP, Generator, Strength Analyzer, and Bitwarden Importer
`oriel-domain` SHALL provide RFC 6238 TOTP (`SHA1`/`SHA256`/`SHA512`, 6–8 digits, configurable period), CSPRNG password & EFF diceware passphrase generators (respecting `passwordrules` constraints when supplied), `zxcvbn`-equivalent password strength estimation with user-input dictionary penalties, and lossless Bitwarden JSON (both unencrypted and password-encrypted exports, including `fido2Credentials` and `sshKey`) and CSV importers.

#### Scenario: Bitwarden JSON import preserves passkeys, TOTP, URIs, and folders
- **WHEN** `import_bitwarden_json` parses a Bitwarden export containing folders, logins with multiple URI match rules, TOTP seeds, `fido2Credentials`, cards, identities, notes, and SSH keys
- **THEN** every supported entity is mapped into canonical `oriel-domain` items with zero silent field drops, and any unsupported legacy attribute is reported in the import summary warnings

### Requirement: HMAC Domain Index and Agent Capability Primitives
`oriel-domain` SHALL provide `hmac_domain_index(session_handle, etld1)` using an HKDF-derived per-vault index key so clients can query domain-matched records without decrypting the full vault. `oriel-domain` SHALL also define the canonical `SecretHandle` (`pk_ref:<ulid>`), `AgentGrant` (principal ID, scoped item IDs/tags, allowed eTLD+1/hosts, allowed operations, TTL, max uses, user-presence policy), and hybrid-signed grant verification.

#### Scenario: Expired or out-of-scope agent grant fails verification
- **WHEN** `verify_agent_grant` evaluates an `AgentGrant` whose `expires_at` is in the past or whose target host is absent from `allowed_hosts`
- **THEN** verification MUST return a typed policy error (`GrantExpired` or `DomainNotAllowed`)
