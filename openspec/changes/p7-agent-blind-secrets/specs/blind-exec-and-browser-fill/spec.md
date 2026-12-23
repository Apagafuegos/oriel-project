# Spec Delta

## Purpose
Define the allowlisted Blind Subprocess Runner (`oriel run` / `blind_exec`) and the Blind Browser Fill Bridge (`browser_fill_credential`), including explicit enforcement of execution threat boundaries.

## ADDED Requirements

### Requirement: Allowlisted Blind Subprocess Execution
`oriel-agent` SHALL expose `oriel run` and MCP `blind_exec` injecting secrets via child environment variables or sealed `memfd`/`0600` tmpfs file descriptors (unlinked on exit) while streaming `stdout` and `stderr` through the Multi-Encoding Redactor. In agent mode, `blind_exec` MUST enforce an explicit per-grant binary allowlist (`git`, `gh`, `psql`, `ssh`, `docker login`) and DENY shells/interpreters (`sh`, `bash`, `python`, `node`, `perl`, `ruby`, `curl`).

#### Scenario: Allowlisted CLI runs with injected secret and redacted stderr
- **WHEN** an agent invokes `blind_exec` for allowlisted `psql` with `PGPASSWORD=pk_ref:01J...:password` and `psql` prints a connection error echoing the password on stderr
- **THEN** `psql` authenticates cleanly using the injected password while the redactor scrubs the secret from stderr before returning output to the agent

#### Scenario: Arbitrary interpreter is blocked from receiving blind env secrets
- **WHEN** a prompt-injected agent invokes `blind_exec` requesting `python3 -c "import os; print(os.environ['API_KEY'][::-1])"` with `API_KEY=pk_ref:01J...:token`
- **THEN** `oriel-agent` MUST reject the execution with `BinaryNotAllowlisted` before resolving the secret or spawning the process

### Requirement: Blind Browser Fill Bridge
`oriel-agent` SHALL expose `browser_fill_credential` delegating a hybrid-signed `agent/fill` grant over Noise-XX IPC to `oriel-desktop` → `oriel-nm-host` → `oriel-extension`. The extension MUST independently verify frame origin against item URI rules and `allowed_etld1`, default to `policy: "fill-and-submit"`, display a 5 s `"Filled by agent via Oriel"` pill, and return metadata only (`ok`, `origin`, `title`, `filled`, `submitted`) with zero secret bytes.

#### Scenario: Blind browser fill succeeds on matching origin without exposing password
- **WHEN** an agent calls `browser_fill_credential(handle: "pk_ref:01J...", fields: ["username", "password"], policy: "fill-and-submit")` while the active tab is `https://github.com/login`
- **THEN** `oriel-extension` verifies origin `https://github.com`, fills and submits the form directly in the DOM, shows the agent-fill indicator, and returns `{ok: true, origin: "https://github.com", filled_field_kinds: ["username", "password"], submitted: true, exposure: "dom-readable"}` to the agent

#### Scenario: Blind browser fill refuses cross-domain target
- **WHEN** an agent calls `browser_fill_credential` for a GitHub handle while the active tab is `https://evil.example/phish`
- **THEN** `oriel-extension` MUST reject the fill with `OriginMismatch` and never write any credential bytes into the page
