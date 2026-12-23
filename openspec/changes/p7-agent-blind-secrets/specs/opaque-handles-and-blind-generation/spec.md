# Spec Delta

## Purpose
Define the opaque secret handle protocol (`pk_ref:<ulid>`), metadata-only vault discovery, and blind secret/SSH-key generation so AI agents can create and reference credentials without ever observing plaintext values.

## ADDED Requirements

### Requirement: Opaque Secret Handles and Metadata-Only Discovery
`oriel-agent` SHALL expose `list_secret_handles` and `get_secret_metadata` returning strictly non-secret metadata: opaque handle (`pk_ref:<ulid>`), title, item kind (`login`, `api_key`, `ssh_key`, `custom`), field names, bound `allowed_domains`, and tags. Plaintext secret bytes MUST NEVER appear in any MCP response, error message, log line, or agent-mode CLI output.

#### Scenario: Agent searches for GitHub API credentials
- **WHEN** an authenticated AI agent calls `list_secret_handles(query: "github", domain: "api.github.com")`
- **THEN** `oriel-agent` returns matching handles such as `{handle: "pk_ref:01J...", label: "GitHub Automation PAT", kind: "api_key", fields: ["token"], allowed_domains: ["api.github.com"]}` with zero secret characters anywhere in the payload

#### Scenario: No plaintext retrieval endpoint exists in agent mode
- **WHEN** an agent attempts to inspect a handle via `get_secret_metadata` or triggers a malformed/invalid field reference error
- **THEN** `oriel-agent` returns metadata or a sanitized error code (`InvalidFieldReference`) without ever echoing resolved secret bytes

### Requirement: Blind Secret Generation and Vault Storage
`oriel-agent` SHALL expose `generate_and_store_secret(label, kind, policy, allowed_domains, folder, tags)` supporting strong passwords, passphrases, random API tokens, and Ed25519 SSH keypairs. The secret MUST be generated strictly inside the trusted vault boundary (`oriel-desktop` / `oriel-core` CSPRNG), persisted encrypted in the user's vault, and return ONLY the newly minted `pk_ref:<ulid>` handle, metadata, and (for SSH keys) the **public key** and fingerprint.

#### Scenario: Agent provisions a new service password without seeing it
- **WHEN** an agent calls `generate_and_store_secret(label: "Staging DB", kind: "login", policy: {length: 32, symbols: true}, allowed_domains: ["staging-db.internal"])`
- **THEN** a 32-character CSPRNG password is generated and stored encrypted in the vault, and the agent receives `{handle: "pk_ref:...", label: "Staging DB", fields: ["password"], allowed_domains: ["staging-db.internal"]}` without receiving the generated password

#### Scenario: Agent generates an SSH keypair and receives only the public key
- **WHEN** an agent calls `generate_and_store_secret(kind: "ssh_key", algorithm: "ed25519", label: "Deploy Key")`
- **THEN** the private key is stored encrypted inside the vault and only the `pk_ref` handle, OpenSSH public key (`ssh-ed25519 AAAA...`), and SHA-256 fingerprint are returned to the agent
