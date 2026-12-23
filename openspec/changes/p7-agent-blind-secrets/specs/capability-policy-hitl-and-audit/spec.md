# Spec Delta

## Purpose
Define the `rmcp` MCP server and `oriel` CLI runtime, hybrid agent identity & capability policy engine, desktop Human-in-the-Loop (HITL) approval workflow, instant revocation, and tamper-evident audit logging.

## ADDED Requirements

### Requirement: Official Rust MCP Server (`rmcp`) and Unified CLI
`oriel-agent` SHALL compile as a lean static Rust binary (`oriel`, `< 20 MB` RSS idle) providing both CLI workflows (`oriel login`, `oriel agent enroll`, `oriel agent grant`, `oriel run`, `oriel mcp`) and an MCP server implemented with the official `rmcp` crate supporting `stdio` (default for local coding agents) and authenticated `streamable-http` transports with strict JSON Schema validation (`schemars`).

#### Scenario: Local AI agent connects over stdio MCP transport
- **WHEN** a local MCP host launches `oriel mcp --transport stdio --principal <agent_id>`
- **THEN** `oriel-agent` authenticates to `oriel-desktop` over the Noise-XX hybrid IPC channel using its pinned `Ed25519 + ML-DSA-65` identity key and exposes only the blind-secret MCP toolset (`list_secret_handles`, `get_secret_metadata`, `generate_and_store_secret`, `blind_http_request`, `blind_exec`, `browser_fill_credential`)

### Requirement: Scoped Capability Grants and HITL Approval
Every agent operation MUST be authorized by a signed `AgentGrant` scoping `principal_id`, permitted items/tags, `allowed_domains`, operations (`http`, `exec`, `browser_fill`, `generate`), TTL, `max_uses`/rate limit, and `approval_mode` (`always`, `first_use`, `auto_within_policy`). Default policy SHALL require desktop HITL approval on first use and on every `reprompt_master_password` item.

#### Scenario: First-use grant triggers desktop HITL approval
- **WHEN** an agent invokes `blind_http_request` using a newly granted handle under default `first_use` approval policy
- **THEN** `oriel-desktop` displays an OS/GPUI approval prompt showing the agent name, requested handle label, operation, and target domain; execution proceeds only if the user explicitly approves, and denies with `UserDenied` on rejection or timeout

### Requirement: Real-Time Agent Revocation Enforcement
`oriel-agent` and `oriel-desktop` MUST enforce `agent_revoked` WebSocket events from `oriel-server` within `<= 1 s` and fail closed on new agent requests if offline beyond the configured revocation lease window.

#### Scenario: Revoked agent is blocked immediately
- **WHEN** the user revokes an agent principal from `oriel-desktop` or `oriel-mobile-android` via `oriel-server`
- **THEN** subsequent MCP tool calls from that agent fail immediately with `PrincipalRevoked`

### Requirement: Tamper-Evident Metadata-Only Audit Trail
Every blind discovery, generation, HTTP proxy execution, subprocess run, browser fill, policy denial, and approval decision SHALL be written to `oriel-store`'s SHA-512 hash-chained audit log and synced to `oriel-server`'s `/api/v1/agents/audit` endpoint, recording strictly metadata (`timestamp`, `principal_id`, `grant_id`, `pk_ref`, `operation`, `target_host_or_binary`, `redaction_count`, `decision`) and zero secret values.

#### Scenario: Security redaction event is visible in audit trail
- **WHEN** `blind_http_request` redacts 2 occurrences of an echoed token from an upstream response
- **THEN** the audit entry records `redaction_count = 2` and the target host so the user can inspect suspicious upstream behavior in `oriel-desktop`
