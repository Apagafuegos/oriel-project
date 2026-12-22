# Tasks

> **Delegation rule:** The Frontend Master (`claudeAgent/claude-opus-5-5`) implements `[MASTER-ONLY]` tasks directly. `[DELEGATE: pi-deepseek]` goes to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`; `[DELEGATE: vibe-deepseek]` goes to `acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017`.
> **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`
> Every delegated task is capped at 300 changed lines and 5 files; if it does not fit, the Master splits it before delegating. All paths are in the `pk-extension` repository.
> Briefs for engine tasks (sections 4 to 6) MUST list `test/holdout/` as off limits.

## 1. Contracts and Repository Foundation

- [x] 1.1 [MASTER-ONLY] Settle contract additions CR-1 to CR-7 (design.md section 12) with the Backend Master and record the agreed names, versions and any refusal with its stated fallback in `docs/contracts.md`. Verify: each row is marked agreed or refused with a linked `pk-core` or `pk-server` issue.
- [x] 1.2 [MASTER-ONLY] Create the WXT repository with exact pins, ultra-strict TypeScript, Biome, ESLint sink bans, a forbidden-import rule for `entrypoints/content` and a `fetch`/`WebSocket` ban outside `src/vault/net.ts`. Verify: `pnpm install --frozen-lockfile && pnpm lint && pnpm typecheck`.
- [x] 1.3 [MASTER-ONLY] Write the per-browser manifest function (permissions, optional permissions, CSP, Firefox `data_collection_permissions`, Safari exclusions) with snapshot tests for each target. Verify: `pnpm vitest run manifest && pnpm build:all && pnpm web-ext lint -s .output/firefox-mv3`.
- [x] 1.4 [DELEGATE: pi-deepseek] Add CI workflows for lint, typecheck, unit, build of three targets and `size-limit` budgets (30, 3, 25, 90 and 900 KB gz). Files: `.github/workflows/ci.yml`, `size-limit.json`, `package.json`. Verify: `pnpm size` passes on the skeleton and fails with a temporary 50 KB import.

## 2. Background, Session and Sync

- [x] 2.1 [MASTER-ONLY] Define the message protocol, Valibot schemas and sender-class policy table in `src/protocol/`, with the router that derives identity from sender data and rejects by default. Verify: `pnpm vitest run protocol`, including 10,000 fuzzed messages per handler and forged-origin cases.
- [x] 2.2 [MASTER-ONLY] Implement `src/vault/session.ts`: WASM loading, unlock, wrapped session blob, rehydration with a single in-flight guard, absolute deadlines, lock fan-out and key rotation. Verify: `pnpm vitest run session`, including tampered blob, expired deadline during suspension and concurrent wake-ups.
- [x] 2.3 [DELEGATE: pi-deepseek] Implement auto-lock triggers (alarms, `idle`, manual, startup) calling the 2.2 API, with a capability fallback where `locked` is not reported. Files: `src/vault/auto-lock.ts`, `test/vitest/auto-lock.test.ts`. Verify: `pnpm vitest run auto-lock`.
- [x] 2.4 [DELEGATE: pi-deepseek] Implement the IndexedDB ciphertext cache (envelopes, folders, cursor, encrypted write queue) with typed errors. Files: `src/vault/cache.ts`, `test/browser/cache.test.ts` (real browsers, because Node has no IndexedDB). Verify: `pnpm vitest run cache`, including a check that no plaintext test value appears in the database.
- [x] 2.5 [MASTER-ONLY] Implement onboarding authentication: server URL policy, OPAQUE start and finish, second factors, rotating tokens and offline unlock with progressive delay (needs CR-2). Verify: `pnpm vitest run auth` against `test/mock-server`, and `PK_SERVER_URL=<url> pnpm vitest run real-server` against a real `pk-server`.
- [x] 2.6 [MASTER-ONLY] Implement the item mutation path: encrypt, queue, `expected_revision`, 409 to conflict copy (needs CR-1). Verify: `pnpm vitest run mutations`.
- [x] 2.7 [DELEGATE: pi-deepseek] Implement delta sync and WebSocket reconnection with jittered backoff over `src/vault/net.ts` (needs CR-7). Files: `src/vault/{sync,ws}.ts`, `test/vitest/sync.test.ts`. Verify: `pnpm vitest run sync`.
- [x] 2.8 [MASTER-ONLY] Implement permission modes: onboarding request, dynamic script registration, reconciliation on revocation, server-origin permission and `activeTab` injection. Verify: `pnpm test:e2e --grep permission-modes` in Chrome and Firefox.
- [x] 2.9 [DELEGATE: pi-deepseek] Implement clipboard copy and clear with offscreen support on Chromium, optional read-verified clearing and clear on lock. Files: `src/vault/{clipboard,clipboard-device}.ts`, `entrypoints/offscreen/{index.html,main.ts}`, `test/vitest/clipboard.test.ts`. Verify: `pnpm vitest run clipboard && pnpm test:e2e --grep clipboard`.
- [x] 2.10 [MASTER-ONLY] Connect the real vault: an in-memory index of summaries with search and address matching, the parts that each item type can fill, sealed site settings and generator history, device settings, and the `items/*`, `settings/*` and `fill/request` handlers. Autofill had only ever run with the table of the end-to-end tests. Verify: `pnpm vitest run items && pnpm test:e2e --grep product`, which fills a page with the extension as it is shipped.
- [x] 2.11 [MASTER-ONLY] Let the user confirm the master password for items with `reprompt`, in the popup and in the extension window. A confirmation counts for one item and five minutes, and ends when the vault is locked. Wrong passwords count together with those for unlocking. Verify: `pnpm vitest run reprompt`.

## 3. Extension Pages

- [x] 3.1 [MASTER-ONLY] Build the UI foundation: token and icon integration, i18n loader, typed background client, and the first canonical screen (popup current-site list) with keyboard model and axe checks. Verify: `pnpm vitest run ui-foundation && pnpm test:e2e --grep popup-list`.
- [x] 3.2 [DELEGATE: pi-deepseek] Build popup search with a virtualized list for 10,000 items, following 3.1. Files: `src/ui/{Search,VirtualList}.tsx`, `test/vitest/search.test.tsx`. Verify: `pnpm vitest run search` with search p95 under 50 ms.
- [x] 3.3 [DELEGATE: pi-deepseek] Build the item detail view for all item types with reveal, copy and TOTP countdown. Files: `src/ui/ItemDetail.tsx`, `src/ui/fields/{SecretField,TotpField}.tsx`, `test/vitest/item-detail.test.tsx`. Verify: `pnpm vitest run item-detail`, including the markup-as-text case.
- [x] 3.4 [DELEGATE: pi-deepseek] Build the item create and edit form for login, card and identity, with addresses and match rules. Files: `src/ui/edit/{ItemForm,LoginForm,CardForm,IdentityForm}.tsx`, `test/vitest/item-form.test.tsx`. Verify: `pnpm vitest run item-form`.
- [x] 3.5 [DELEGATE: pi-deepseek] Extend editing to notes, SSH keys, API keys and custom fields. Notes need no form of their own, because every item has them. Files: `src/ui/edit/{SshKeyForm,ApiKeyForm,CustomFields}.tsx`, `test/vitest/item-form-extra.test.tsx`. Verify: `pnpm vitest run item-form-extra`.
- [x] 3.6 [DELEGATE: pi-deepseek] Build the generator view with strength display and encrypted history. Files: `src/ui/{Generator,GeneratorHistory}.tsx`, `test/vitest/generator-ui.test.tsx`. Verify: `pnpm vitest run generator-ui`.
- [x] 3.7 [DELEGATE: pi-deepseek] Build the options pages for timeout, permission mode, clipboard, autofill, never-save sites and field overrides. Files: `entrypoints/options/App.tsx`, `src/ui/settings/{Security,Autofill,Sites}.tsx`, `test/vitest/options.test.tsx`. Verify: `pnpm vitest run options`.
- [x] 3.8 [DELEGATE: pi-deepseek] Build the onboarding screens (server, sign-in, second factor, permission explanation) over the 2.5 and 2.8 APIs. Files: `src/ui/onboarding/{Server,SignIn,SecondFactor,Permissions}.tsx`, `test/vitest/onboarding.test.tsx`. Verify: `pnpm vitest run onboarding`.
- [x] 3.9 [MASTER-ONLY] Add the side panel (Firefox sidebar) reusing 3.1 to 3.3, plus toolbar badge states for count, locked, minimal mode and offline. The popup and the panel share `src/ui/App.tsx`. Files: `entrypoints/sidepanel/main.tsx`, `src/vault/badge.ts`, `test/vitest/badge.test.ts`. Verify: `pnpm vitest run badge && pnpm test:e2e --grep sidepanel`.

## 4. Fixture Corpus and Classifier

- [x] 4.1 [MASTER-ONLY] Write the fixture batch format, expectation schema, `*.pk.test` HTTPS server, materializer, corpus counter and scoring reporter, with one canonical batch in `test/fixtures/plain/en-basic.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete && pnpm vitest run corpus-tools`.
- [x] 4.2 [DELEGATE: vibe-deepseek] Add 10 plain fixtures: English sign-in, sign-up and change-password without `form` elements. File: `test/fixtures/plain/en-forms.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete`.
- [x] 4.3 [DELEGATE: vibe-deepseek] Add 10 plain fixtures in Spanish, French, Portuguese and Italian. File: `test/fixtures/plain/romance.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete`.
- [x] 4.4 [DELEGATE: vibe-deepseek] Add 10 plain fixtures in German, Dutch, Polish, Russian and Turkish. File: `test/fixtures/plain/euro-east.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete`.
- [x] 4.5 [DELEGATE: vibe-deepseek] Add 10 plain fixtures: Japanese, Chinese and Korean sign-in, plus cards, identities and API-key forms in English. File: `test/fixtures/plain/cjk-items.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete`.
- [x] 4.6 [DELEGATE: vibe-deepseek] In a session that never sees engine code, write 36 holdout plain fixtures from the spec covering all 13 languages, in 3 calls of 12. Files: `test/holdout/{latin,slavic-turkic,cjk}.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete --holdout`.
- [x] 4.7 [MASTER-ONLY] Implement `src/engine/{signals,classify,group,intent}.ts` with vetoes, grouping, `explain()` and closed Shadow DOM resolution, on the `pk-design` lexicon. Verify: `pnpm vitest run classify --browser && pnpm vectors` with score equality on all conformance vectors.
- [x] 4.8 [MASTER-ONLY] Implement the detection lifecycle `src/engine/lifecycle.ts`: startup probe, focus activation, scoped throttled observer, router handling and teardown. Verify: `pnpm vitest run lifecycle --browser`, including zero observers after 30 s idle and the 200-cycle leak check.
- [x] 4.9 [MASTER-ONLY] Tune weights and lexicon through reviewed `pk-design` changes until the visible corpus meets the overall and per-language thresholds. Verify: `pnpm corpus:score --gate`.

## 5. Targeting, Filling and Menu Security

- [x] 5.1 [MASTER-ONLY] Implement the visibility gate `src/engine/visibility.ts` with hostile cases (opacity, clip, off-screen, one pixel, covered, scrolled). Verify: `pnpm vitest run visibility --browser`.
- [x] 5.2 [MASTER-ONLY] Implement per-document Ports, two-phase fill, the target decision table and origin re-verification in `src/engine/target.ts` and the background fill handler. Verify: `pnpm vitest run target && pnpm test:e2e --grep "target|navigation-race"`.
- [x] 5.3 [MASTER-ONLY] Implement `src/engine/set-value.ts` with the three strategies, read-back, selects, editable content, split codes and `maxlength` handling. Verify: `pnpm vitest run set-value --browser` in Chromium and Firefox.
- [x] 5.4 [MASTER-ONLY] Write the 24 security fixtures and driver scripts using real input events: clickjacking overlays, flicker, partial clicks, token replay, embedded menu page, keyboard lures, decoys, opaque origins and hidden frames. Files: `test/fixtures/security/*.fixture.ts`, `test/e2e/clickjacking.spec.ts`. Verify: `pnpm corpus:check --allow-incomplete`, and each attack succeeds against a deliberately unprotected test menu.
- [x] 5.5 [MASTER-ONLY] Prototype the Firefox and Safari visibility fallback against 5.4 and record the go/no-go per browser in `docs/clickjacking.md`. Verify: 20 repetitions of each fixture with zero activations, or a recorded decision to use popup completion.
- [x] 5.6 [MASTER-ONLY] Implement `src/overlay/{host,position,guard,token}.ts`: closed root, popover host, modal-dialog placement, single-use token, tamper lockout and frame pre-creation. Verify: `pnpm test:e2e --grep "overlay|clickjacking"`.
- [x] 5.7 [MASTER-ONLY] Implement the menu frame security core `entrypoints/menu/gate.ts`: token claim, IntersectionObserver v2, 300 ms arming, trusted press-and-release and keyboard forwarding. Verify: `pnpm vitest run menu-gate --browser && pnpm test:e2e --grep clickjacking`.
- [x] 5.8 [DELEGATE: pi-deepseek] Build the menu views (logins, cards, identities, passkeys, generator, locked, empty) on 5.7 with listbox semantics and accessible mode. Files: `entrypoints/menu/{App,Option,States}.tsx`, `test/vitest/menu-ui.test.tsx`. Verify: `pnpm vitest run menu-ui && pnpm size`.
- [x] 5.9 [DELEGATE: vibe-deepseek] Add 6 React 19 fixture routes (controlled, uncontrolled, formatted, delayed, dialog, shadow host) that expose application state. Files: `test/fixtures/framework/react/{App.tsx,routes.tsx,expect.ts}`. Verify: `pnpm test:e2e --grep react`.
- [x] 5.10 [DELEGATE: vibe-deepseek] Add the same 6 routes for Vue 3, including `v-model.lazy`. Files: `test/fixtures/framework/vue/{App.vue,routes.ts,expect.ts}`. Verify: `pnpm test:e2e --grep vue`.
- [x] 5.11 [DELEGATE: vibe-deepseek] Add the same 6 routes for Angular 20, including `updateOn: 'blur'`. Files: `test/fixtures/framework/angular/{main.ts,routes.ts,expect.ts}`. Verify: `pnpm test:e2e --grep angular`.
- [x] 5.12 [DELEGATE: vibe-deepseek] Add the same 6 routes for Svelte 5. Files: `test/fixtures/framework/svelte/{App.svelte,routes.ts,expect.ts}`. Verify: `pnpm test:e2e --grep svelte`.
- [x] 5.13 [DELEGATE: vibe-deepseek] Add 6 Lit routes with nested open and closed shadow roots. Files: `test/fixtures/framework/lit/{app.ts,routes.ts,expect.ts}`. Verify: `pnpm test:e2e --grep lit`.
- [x] 5.14 [DELEGATE: vibe-deepseek] Add 6 Stencil routes with form-associated components. Files: `test/fixtures/framework/stencil/{app.tsx,routes.ts,expect.ts}`. Verify: `pnpm test:e2e --grep stencil`.

## 6. Flows and Item Types

- [x] 6.1 [MASTER-ONLY] Implement identifier-first continuation in `src/engine/continuation.ts` (tab, item, origin, 120 s, once per step). Verify: `pnpm vitest run continuation && pnpm test:e2e --grep continuation`.
- [x] 6.2 [DELEGATE: vibe-deepseek] Add 18 single-page and multi-step fixtures in 3 batches: identifier-first, late insertion, re-render, redirects, failed sign-in and router changes. Files: `test/fixtures/flow/{steps,rerender,save}.fixture.ts`. Verify: `pnpm corpus:check --allow-incomplete`.
- [x] 6.3 [MASTER-ONLY] Implement save detection and bounded candidate storage in `src/engine/save-detect.ts` and `src/vault/candidates.ts`. Verify: `pnpm vitest run save && pnpm test:e2e --grep save`, including expiry, lock and tab-close deletion.
- [x] 6.4 [DELEGATE: pi-deepseek] Build the save and update notice UI in `entrypoints/notice/` on the 5.6 host, with edit, never-save and unlock-then-save. Files: `entrypoints/notice/{index.html,App.tsx}`, `test/vitest/notice.test.tsx`. Verify: `pnpm vitest run notice && pnpm test:e2e --grep notice`.
- [x] 6.5 [DELEGATE: pi-deepseek] Implement in-field generation: parse `passwordrules` and limits, write encrypted history before filling, fill new and confirmation fields. Files: `src/engine/generate.ts`, `src/vault/generator-history.ts`, `test/vitest/generate.test.ts`. Verify: `pnpm vitest run generate`, including the crash-recovery order check.
- [x] 6.6 [DELEGATE: pi-deepseek] Implement TOTP fill with near-expiry handling and optional auto-copy. Files: `src/engine/totp.ts`, `test/vitest/totp.test.ts`. Verify: `pnpm vitest run totp`.
- [x] 6.7 [DELEGATE: pi-deepseek] Implement card and identity value formatting (expiry formats, month and country tables, name splitting) as pure functions. Files: `src/engine/format/{card,identity}.ts`, `test/vitest/format.test.ts`. Verify: `pnpm vitest run format`.
- [x] 6.8 [MASTER-ONLY] Implement split-frame card filling and the cross-site confirmation window. Verify: `pnpm test:e2e --grep "card-frames|cross-site-confirm"`.
- [x] 6.9 [DELEGATE: pi-deepseek] Implement custom fields, API-key filling, per-site disable and field-kind overrides through the context menu. Files: `src/engine/{custom-fields,overrides}.ts`, `src/vault/site-settings.ts`, `test/vitest/overrides.test.ts`. Verify: `pnpm vitest run overrides`, including that overrides cannot bypass 5.1 and 5.2.
- [x] 6.10 [DELEGATE: pi-deepseek] Implement the quirks interpreter over the `pk-design` schema. Files: `src/engine/quirks.ts`, `test/vitest/quirks.test.ts`. Verify: `pnpm vitest run quirks`.
- [x] 6.11 [DELEGATE: pi-deepseek] Implement the fill commands: keyboard shortcut with best-match choice, context menu and popup fill, with partial-result notices. Files: `src/engine/commands.ts`, `src/ui/FillResult.tsx`, `test/vitest/commands.test.ts`. Verify: `pnpm vitest run commands && pnpm test:e2e --grep shortcut`.

## 7. Passkeys

- [x] 7.1 [MASTER-ONLY] Implement the MAIN-world shim, single handshake, native capture and all fallback paths in `entrypoints/webauthn-{main,bridge}.ts` and `src/webauthn/{bridge,channel}.ts`. Verify: `pnpm test:e2e --grep webauthn-shim && pnpm size`.
- [x] 7.2 [MASTER-ONLY] Implement background handling: origin and `rpId` checks, permissions policy, client data, `user_verified` (needs CR-6), create rules and persist-before-return. Verify: `pnpm vitest run webauthn` with an independent relying-party verifier.
- [x] 7.3 [MASTER-ONLY] Implement conditional sign-in in the inline menu with parallel native request, plus opt-in conditional creation. Verify: `pnpm test:e2e --grep conditional`.
- [x] 7.4 [DELEGATE: pi-deepseek] Build the passkey prompt window (create, choose, verify, use another device) over the 7.2 API. Files: `src/ui/passkey/{Create,Choose,Verify}.tsx`, `test/vitest/passkey-ui.test.tsx`. Verify: `pnpm vitest run passkey-ui`.
- [x] 7.5 [DELEGATE: pi-deepseek] Add 12 WebAuthn fixtures with a local relying party: create, get, conditional, abort, exclude, frame policy, related origin, public-suffix `rpId` and non-publicKey calls. Files: `test/fixtures/webauthn/{ceremonies,edge}.fixture.ts`, `test/mock-server/rp.ts`. Verify: `pnpm corpus:check --allow-incomplete && pnpm test:e2e --grep webauthn`.

## 8. Desktop Bridge and Agent Fill

- [x] 8.1 [DELEGATE: pi-deepseek] Build the mock native host used by tests: scripted scenarios over length-prefixed frames. Files: `test/mock-host/{main.ts,scenarios.ts,install.ts}`. Verify: `pnpm vitest run mock-host`.
- [x] 8.2 [MASTER-ONLY] Implement the bridge client in `src/bridge/`: optional permission, port lifecycle, handshake as endpoint, pinned identity and frame limits (needs CR-3). Verify: `pnpm vitest run bridge` against `test/mock-host`, including replay, reorder, identity change and pre-pairing messages.
- [x] 8.3 [DELEGATE: pi-deepseek] Build the pairing and desktop-integration settings UI with the five-word comparison. Files: `src/ui/settings/{Pairing,Desktop}.tsx`, `test/vitest/pairing.test.tsx`. Verify: `pnpm vitest run pairing`.
- [ ] 8.4 [MASTER-ONLY] Implement unlock-with-desktop and lock synchronization, with sealed session transfer and account matching. Built, but open until CR-8: the session is protected only by the channel and not sealed to a key of its request. Verify: `pnpm vitest run bridge-unlock && pnpm test:e2e --grep bridge`.
- [x] 8.5 [MASTER-ONLY] Implement launcher open-and-fill (needs CR-5) as a tab-bound, single-use, 60-second pending fill. Verify: `pnpm test:e2e --grep open-and-fill`, including the redirect case.
- [x] 8.6 [MASTER-ONLY] Implement `agent/fill` in `src/agent/`: grant verification (needs CR-4), ordered checks, policies, clear after 2 s, visible notice requirement, stop control and secret-free results. Verify: `pnpm vitest run agent-fill && pnpm test:e2e --grep agent-fill`, with one test per error code and a scan of results and logs for filled values.
- [x] 8.7 [MASTER-ONLY] Write the agent-fill limitation text, the acknowledgement step and `docs/agent-fill.md`. Verify: `pnpm test:e2e --grep agent-consent`.

## 9. Release Gates

- [ ] 9.1 [DELEGATE: pi-deepseek] Implement the performance harness: popup paint, focus-to-menu (first and warm), fill, rehydration, mutation storm and heap, with at least 50 samples each. Files: `test/perf/{latency,load}.spec.ts`, `test/perf/report.ts`. Verify: `pnpm perf --gate`.
  > Note: The harness is there. Stays open because the gate fails on one value: the background uses 69.5 MB of the allowed 60 right after a password check, because Argon2 needs 64 MB and WebAssembly memory never shrinks (5.7 MB after a restart). "Choice to filled" is close to its limit, with a p95 between 27.8 and 31.6 ms in three runs and 30 allowed.
- [ ] 9.2 [DELEGATE: pi-deepseek] Implement the Firefox runner (Puppeteer BiDi) executing the shared end-to-end scenarios against the packaged xpi. Files: `test/e2e/firefox/{runner,driver}.ts`. Verify: `pnpm test:e2e:firefox`.
- [ ] 9.3 [MASTER-ONLY] Run the complete corpus including holdout and fix engine causes until every accuracy and safety threshold passes in Chrome and Firefox. Verify: `pnpm corpus:check && pnpm corpus:score --gate --holdout && pnpm test:safety --repeat 20`.
  > Note: Overall, the holdout passes in both browsers (precision 1.0, recall 0.982). Russian alone has a recall of 0.83 there (10 of 12 fields), which the gate refuses because it also applies the limit per language. Already so on `main`.
- [ ] 9.4 [MASTER-ONLY] Perform a security review of the message boundary, overlay, WebAuthn bridge and agent fill, and record findings and resolutions in `docs/security-review.md`. Verify: no open high or medium findings, and `pnpm audit --prod` is clean.
  > Note: Reviewed in `docs/security-review.md`. Stays open because of S-1, which needs CR-9.
- [x] 9.5 [DELEGATE: pi-deepseek] Implement the release workflow: reproducible Chromium zip, Firefox xpi with source archive, Safari bundle and checksums. Files: `.github/workflows/release.yml`, `scripts/{package,checksums}.ts`. Verify: two clean `pnpm release:dry-run` runs give identical checksums.
- [ ] 9.6 [MASTER-ONLY] Prepare store listings and permission justifications, confirm with AMO that `required: ["none"]` is acceptable for user-hosted encrypted sync, and test the Safari bundle in the `pk-apple` container. Verify: the AMO answer is recorded in `docs/store-review.md`, and the macOS Safari smoke test passes.
  > Note: `docs/store-review.md` has the texts, the reasons and the question for AMO. Sending it and the Safari test are open.
