# Proposal

## Why

The browser extension is where a password manager is judged: a missed field, a wrong subdomain or a laggy menu sends users back to Bitwarden, and a clickjacked menu leaks their credentials. This change delivers a Chromium, Firefox and Safari MV3 extension whose autofill is measured against a fixture corpus with hard precision, safety and latency gates rather than judged by anecdote.

**Target repository:** `oriel-extension` (independent repository, no monorepo). **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`). **Priority phase:** 4, the top client priority.

## What Changes

- Introduce the **`oriel-extension`** repository: WXT, strict TypeScript, SolidJS extension pages, and framework-free content scripts.
- **Shell and session:** popup, side panel and options; vault keys held only by the background through `@oriel/core-wasm`; encrypted session rehydration, auto-lock, clipboard clearing, encrypted offline cache and live sync with `oriel-server`.
- **Permission modes:** full mode (host access granted during onboarding) and a minimal mode using only `activeTab`.
- **Autofill engine:** event-driven detection, deterministic scoring, hard vetoes, open and closed Shadow DOM, single-page-app support, framework-safe filling, multi-step sign-in, save and update prompts, generator, TOTP, cards, identities, API keys and custom fields.
- **Inline menu:** extension-origin UI in a hardened overlay with layered clickjacking defenses and full keyboard operation.
- **Passkeys:** creation, sign-in and Conditional UI on Chromium and Firefox with native fallback; Safari defers to the OS provider.
- **Bridges:** authenticated pairing with `oriel-desktop`, unlock-with-desktop, lock synchronization, and the `agent/fill` hook used by Phase 7.
- **Quality gates:** 150 or more fixtures, accuracy and safety thresholds, cross-browser end-to-end runs, and latency, CPU, heap and bundle budgets, all blocking in CI.

**Out of scope / deferred:**
- The Safari container app, native handler and OS credential provider (`p6-mobile-apps`, `oriel-apple`).
- The native messaging host, installer and desktop approval UI (`p5-desktop-app-gpui`), and the agent CLI/MCP server (`p7-agent-blind-secrets`). This change ships the extension end of both contracts plus a mock host.
- Automatic fill on page load. It is not offered, even as a setting.
- Firefox for Android and Kiwi-style Chromium mobile builds; FIDO CXF import/export (v1.1); organization administration (vault items from collections are usable, but membership is managed elsewhere).
- WebAuthn related-origin requests and the PRF and largeBlob extensions, which fall back to the browser's native handling.

## Capabilities

### New Capabilities
- `extension-shell-and-session`: Multi-browser extension shell, permission modes, vault session custody, locking, sync, message-boundary validation and clipboard hygiene.
- `autofill-engine`: Field detection, classification, targeting, framework-safe filling, multi-step flows, save/update, generation, TOTP and non-login item filling.
- `inline-menu-and-clickjacking`: In-page suggestion UI, positioning, keyboard and assistive-technology behavior, and defenses against UI redressing.
- `passkeys-webauthn`: WebAuthn creation and assertion through the extension with Conditional UI, origin validation and native fallback.
- `extension-native-and-agent-bridge`: Paired desktop channel, unlock and lock synchronization, launcher-initiated fill, and blind agent fill.
- `autofill-quality-and-perf-gates`: Fixture corpus, accuracy and safety thresholds, cross-browser end-to-end coverage and performance budgets.

### Modified Capabilities

## Impact

- New repository `oriel-extension`, publishing a Chromium `.zip`, a Firefox `.xpi` with source archive, and a Safari resource bundle consumed by `oriel-apple`, each with a SHA-256 checksum.
- Depends on pinned `@oriel/core-wasm` (`p1`), the `oriel-server` OpenAPI client (`p2`), and `@oriel/design-tokens`, `@oriel/icons`, `@oriel/i18n` and `@oriel/autofill-lexicon` (`p3`).
- **Cross-repo contract additions needed from `oriel-core`**, not yet named in `p1-core-crypto-protocol`: item encryption for save/update, OPAQUE client login steps, a Noise endpoint and grant verification inside `@oriel/core-wasm`, and a launcher `fill/open` message in `oriel-ipc-proto`. They are listed with signatures in design.md section 12 and must be settled by both Masters before milestone M4.1 closes.
- Consumed by `p5` (native bridge), `p6` (Safari bundle) and `p7` (`agent/fill`).
