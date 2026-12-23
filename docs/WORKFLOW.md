# Multi-Agent Orchestration & Engineering Workflow (`docs/WORKFLOW.md`)

This document codifies how the Backend Master, Frontend Master, and DeepSeek implementers collaborate across the 8 product repositories using OpenSpec and T3 Code delegation.

---

## 1. Master / Implementer Architecture

```mermaid
flowchart LR
    HUB["oriel-project\n(OpenSpec Hub)"]

    BM["Backend Master\nantigravity/gemini-4-neon"]
    FM["Frontend Master\nclaudeAgent/claude-opus-5-5"]

    DS_PI["DeepSeek Flash Latest (Pi)\npi/fireworks/.../deepseek-flash-latest"]
    DS_VIBE["DeepSeek V4.1 Flash (Vibe)\nacpRegistry_mistral_vibe/deepseek-v4-1-flash-1017"]

    HUB --> BM
    HUB --> FM

    BM -->|"Bounded Rust tasks\n(oriel-core, oriel-server, oriel-agent)"| DS_PI
    FM -->|"Sequential repo tasks\n(oriel-design, oriel-extension, oriel-desktop, mobile)"| DS_PI
    FM -->|"Parallel leaf fan-out\n(fixtures, lexicon, i18n, blind tests)"| DS_VIBE
```

### Exact Model IDs (Verified in T3 Code `orchestrator_capabilities`)
- **Backend Master:** `providerInstanceId: "antigravity"`, `model: "gemini-4-neon"`, `options: {"thought_level": "high"}`
- **Frontend Master:** `providerInstanceId: "claudeAgent"`, `model: "claude-opus-5-5"`, `options: {"effort": "high"}`
- **DeepSeek Implementer (Pi / Fireworks):** `providerInstanceId: "pi"`, `model: "fireworks/accounts/fireworks/routers/deepseek-flash-latest"`, `options: {"thinking": "low"}` *(keep thinking low/off on simple tasks to prevent overthinking!)*
- **DeepSeek Implementer (Mistral Vibe):** `providerInstanceId: "acpRegistry_mistral_vibe"`, `model: "deepseek-v4-1-flash-1017"`, `options: {"thinking": "low"}`

---

## 2. Standard Execution Loop Per OpenSpec Change

1. **Master Sync & Contract Check:**
   - The owning Master reads `proposal.md`, `specs/`, `design.md`, and `tasks.md` in `oriel-project`.
   - If the change crosses the Backend ↔ Frontend boundary (e.g., new `oriel-core-wasm` export, new `oriel-server` endpoint, new `oriel-ipc-proto` message), both Masters confirm the schema signature first.
2. **Master Implements Foundations & `[MASTER-ONLY]` Security Tasks:**
   - The Master sets up the repo skeleton, defines public traits/types/Valibot schemas, writes **the first canonical example of each pattern**, and implements all `[MASTER-ONLY]` cryptographic and security-boundary tasks directly.
3. **Master Delegates Bounded Implementation Tasks to DeepSeek:**
   - Use `delegate_task` with `isolation: "worktree"` (once base commits are in) so parallel DeepSeek tasks never collide on working files.
   - Maximum **2–3 concurrent DeepSeek workers per repo**, strictly disjoint file allowlists.
   - **NEVER** forget the mandatory first line: `"Don't overthink too much. Do exactly this bounded task, then stop."`
4. **Independent Master Review & Merge:**
   - The Master inspects `git diff` line-by-line (never trusting only the handoff summary), runs verification checks if any claim is incomplete, and verifies OpenSpec task compliance.
   - Small polish/typos: Master fixes directly.
   - Substantive findings: send back via a **new** `delegate_task` with numbered `file:line` findings. **Maximum 2 retries** — on the second failure, the Master finishes the task directly.
5. **Cross-Repo Release & Pinning:**
   - When a milestone completes, tag a SemVer release (e.g., `oriel-core v0.1.0`), publish artifacts (`@oriel/core-wasm`, AAR, XCFramework, OpenAPI schema), and open a pinned bump in downstream repos.

---

## 3. Mandatory DeepSeek Task Brief Template

Copy this exact template whenever delegating to either DeepSeek model:

```text
Don't overthink too much. Do exactly this bounded task, then stop.

REPO / WORKTREE: <repo-name> @ <branch-or-task-id>
OPENSPEC CHANGE: <change-name> — Task <N.M>
GOAL (1 sentence): <exact concrete goal>

FILES YOU MAY CREATE OR EDIT (ONLY THESE):
  - <path/to/file1>
  - <path/to/file2>

FILES TO READ FOR CONTEXT (DO NOT EDIT):
  - <path/to/reference-pattern>
  - <path/to/interface-or-schema>

EXACT INTERFACE / CONTRACT:
  <paste exact Rust trait/fn signature, TS type/Valibot schema, or Kotlin/Swift signature>

RULES:
  - No new external dependencies.
  - No `unwrap()` / `expect()` in non-test Rust; no `any` / `innerHTML` / `eval` in TypeScript.
  - Never log secrets, keys, or raw tokens.
  - Keep diff under ~300 lines.
  - Do NOT spawn subagents.
  - If anything is ambiguous, pick the simplest option matching the reference pattern and note it in your final message; do NOT redesign.

VERIFICATION COMMANDS (run all and paste output tail):
  <exact commands, e.g., cargo test -p oriel-domain && cargo clippy -- -D warnings>

FINAL REPORT (max 6 bullets):
  - Files changed
  - Commands run + pass/fail
  - Any assumption or edge case noted
```

---

## 4. Review Checklist (Masters)

Before approving any delegated PR/worktree:
- [ ] Diff touches **only** the allowlisted files and matches the exact interface signature.
- [ ] All OpenSpec requirements & edge cases for the task are satisfied (no silent scope drops or unrequested extras).
- [ ] Zero secret values logged, serialized to debug output, or leaked across trust boundaries.
- [ ] Tests actually assert behavior (no trivial mocks or tautologies) and pass cleanly.
- [ ] Formatting, lints, typechecks, and `cargo audit` / `pnpm audit` pass.
- [ ] Corresponding `- [x]` checkbox in `tasks.md` is ready to be marked done.
