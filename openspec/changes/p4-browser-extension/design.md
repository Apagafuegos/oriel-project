# Design

## Context

`oriel-extension` is the Priority-4 repository and the most security-exposed client: it runs next to hostile JavaScript on every page. It consumes `@oriel/core-wasm` (keys stay in an opaque `SessionHandle(u32)`), the `oriel-server` API, and the `oriel-design` packages. `oriel-store` is native-only, so the extension owns its own ciphertext cache.

```text
oriel-extension/
├── wxt.config.ts                 # one manifest function per browser target
├── entrypoints/
│   ├── background/               # sole owner of WASM, session, sync, policy, bridge
│   ├── content/                  # vanilla TS, isolated world, <= 30 KB gz
│   ├── webauthn-main.ts          # MAIN world shim, <= 3 KB gz (Chromium, Firefox)
│   ├── webauthn-bridge.ts        # isolated half of the shim, <= 2 KB gz (Chromium, Firefox)
│   ├── menu/  notice/            # extension-origin frames (SolidJS)
│   ├── popup/  sidepanel/  options/
│   └── offscreen/                # Chromium clipboard only
├── src/
│   ├── protocol/                 # message schemas and sender-class policy
│   ├── vault/                    # session, cache, sync, item mutation
│   ├── engine/                   # classify, group, visibility, fill, continuation, save
│   ├── overlay/                  # host element, positioning, tamper guard
│   ├── webauthn/  bridge/  agent/
│   └── ui/                       # shared SolidJS components on design tokens
└── test/{fixtures,holdout,vitest,e2e,perf,mock-host,mock-server}/
```

## Goals / Non-Goals

**Goals:**
- Fill what the user chose, where they chose it, or do nothing and say why.
- Assume the page is hostile. The page can cause denial of service on itself; it cannot cause disclosure.
- Make accuracy, safety and speed measurable and blocking.

**Non-Goals:**
- Filling on page load, page-specific scripts, or remotely updated heuristics.
- Protecting a value from the page it was filled into, or from other extensions with access to that page.
- Defending against a compromised browser or operating system account.

## Decisions

### 1. Pinned stack

| Package | Pin | Note |
|---|---|---|
| `wxt` | exact `0.21.x` | Pre-1.0, so every minor may break; upgraded on its own. |
| `typescript` | `5.9.x`, `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` | |
| `solid-js` | exact `1.9.21` | Solid 2 exists, but `@tanstack/solid-virtual` declares a `^1.3.0` peer. Moving is a separate change. |
| `@tanstack/solid-virtual`, `@floating-ui/dom`, `valibot` | exact in lockfile | Valibot is allowed only outside the content script; content uses small hand-written guards. |
| `vitest` browser mode, `@playwright/test`, `puppeteer` | exact | Puppeteer drives Firefox over WebDriver BiDi. |
| `biome`, `eslint-plugin-no-unsanitized` | exact | Bans `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `new Function`. |

Minimum browsers: Chromium 120, Firefox 140 (needed for `data_collection_permissions`), Safari 17 (Popover API).

### 2. Execution contexts and trust

| Context | Trust | May hold | Must never hold |
|---|---|---|---|
| Background | Trusted | WASM handle, tokens, decrypted value for the duration of one action | – |
| Popup, side panel, options | Trusted UI | Summaries, one revealed value | Handle, session blob |
| Menu and notice frames | Trusted code, hostile placement | Summaries for the verified origin | Any secret value |
| Content script (isolated world) | Semi-trusted | Field map; the values of one fill, in local variables | Summaries, item ids beyond the current choice |
| MAIN-world shim | **Untrusted** | WebAuthn options and results | Anything else |
| Page | Hostile | – | – |

Sender class is computed in the background from `sender.id`, `sender.url`, `sender.tab`, `sender.frameId` and `sender.origin`. A handler table maps each message type to its permitted classes, and there is no default-allow entry.

### 3. Permissions and script registration

- Manifest: `storage`, `alarms`, `scripting`, `activeTab`, `contextMenus`, `clipboardWrite`, plus `idle`, `offscreen` and `sidePanel` on Chromium. `optional_permissions`: `nativeMessaging`, `clipboardRead`. `optional_host_permissions`: `https://*/*`, `http://*/*`.
- No static content scripts. Full mode calls `scripting.registerContentScripts` for `content` (isolated, `document_idle`, all frames, `matchOriginAsFallback`), `webauthn-bridge` (isolated, `document_start`) and `webauthn-main` (`MAIN`, `document_start`). Registration is reconciled on install, startup and `permissions.onRemoved`.
- The `oriel-server` origin is requested as its own host permission during onboarding, so sync works in minimal mode without general site access.
- `activeTab` does not cover cross-origin frames. Minimal mode therefore fills the top document and same-origin frames only, and the UI says so.
- `idle` reports `locked` only on Chromium. Firefox reports just `idle`, and Safari has no such API. There only the inactivity deadline applies, and the options page states this.

CSP for extension pages:
`default-src 'none'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' blob: data:; font-src 'self'; connect-src 'self' https: wss: http://localhost:* http://127.0.0.1:* ws://localhost:* ws://127.0.0.1:*; object-src 'none'; base-uri 'none'; form-action 'none'`.
The server origin is user-chosen, so `connect-src` cannot name it. The single network module compares every URL with the configured origin, and lint forbids `fetch` and `WebSocket` elsewhere. Icons are fetched by the background from `/api/v1/icons/{domain}` and passed to pages as blobs.

### 4. Session custody

```text
unlock ─► SessionHandle (WASM memory)
       └► export_session_blob ─► AES-GCM wrap with non-extractable CryptoKey (IndexedDB)
                              ─► storage.session { blob, iv, accountId, absoluteDeadline, idleDeadline }
background wake ─► check deadlines ─► unwrap ─► unlock_with_session_blob ─► new handle
lock / expiry / auth failure ─► lock(handle), delete storage.session entry, rotate CryptoKey
```

- `storage.session` is memory-backed and restricted to trusted contexts (`setAccessLevel` where available). The wrap means neither the session area nor the browser profile alone yields the session. It does not protect against code running as the extension.
- Deadlines are absolute timestamps checked before unwrapping, because alarms may fire late after sleep. No session lasts longer than 7 days, the longest timeout that the settings offer.
- One in-flight promise guards rehydration so that several frames waking the background do not unlock twice.

### 5. Message protocol

```ts
type Envelope<T extends string, P> = { v: 1; id: string; type: T; payload: P };
type Reply<P> = { v: 1; id: string; ok: true; payload: P } | { v: 1; id: string; ok: false; code: ErrorCode };

// content -> background, over one long-lived Port per document
"field/focused"   { fieldRef; kinds: ScoredKind[]; intent: FormIntent; webauthn: boolean }
"fill/ready"      { fillId; fields: { fieldRef; kind }[] }          // after the visibility check
"fill/result"     { fillId; filled: FieldKind[]; skipped: Skip[]; failed: Skip[] }
"save/candidate"  { username?; password; previousPassword?; formIntent }
// background -> content, same Port
"menu/open"       { fieldRef; token; size }
"fill/prepare"    { fillId; itemKinds: FieldKind[]; mode: "user" | "continuation" | "agent" }
"fill/values"     { fillId; values: { fieldRef; kind; value }[]; submit: boolean }
```

**The Port is the document identity.** Each content script opens one Port. The browser destroys it when the document goes away, so a message posted to it can never reach a successor document. Where `sender.documentId` exists it is recorded and compared too. This gives `(tabId, frameId, documentId)` targeting on browsers that lack `documentId`.

**Two-phase fill.** `fill/prepare` carries no values. The content script re-checks the fields and answers `fill/ready` with the exact fields it can fill. Only then does the background re-verify the origin, decrypt those fields and send `fill/values`. A race with navigation therefore ends before decryption.

### 6. Detection pipeline

```text
startup (document_idle): capture listeners focusin, submit, pointerdown + one querySelector probe
   └ probe finds a credential-like input ─► pre-create an empty menu frame in idle time
focusin on editable ─► resolve element through (closed) shadow roots ─► classify local form group
   ├ no accepted field ─► stop
   └ accepted ─► activate: scoped MutationObserver + resize/scroll listeners ─► "field/focused"
deactivate: blur without menu, no continuation, or 30 s idle ─► disconnect everything
```

- Closed roots: `chrome.dom.openOrClosedShadowRoot(host)` on Chromium, `element.openOrClosedShadowRoot` on Firefox. Safari support is feature-detected; without it closed roots are ignored.
- The observer watches the nearest common container of the form group and its shadow root, `childList` and `subtree`, with an attribute filter (`type, name, id, autocomplete, hidden, disabled, readonly, style, class`). Callbacks only set a dirty flag. A pass runs at most every 100 ms and is skipped for records outside the group's ancestors.
- If the group container is itself removed (common in SPA routers), observation moves to the nearest connected ancestor for up to 5 seconds.
- Same-document navigation is seen through the Navigation API where available, otherwise by comparing `location.href` on focus and on observed mutations. History methods are not patched.

### 7. Classification and grouping

Scoring uses `scoring.json` and the precompiled lexicon from `oriel-design`; weights live there, not here. Signals are gathered cheapest first and stop once a kind is decided by a valid `autocomplete` token. Label text is read from `labels`, `aria-labelledby`, `aria-label`, wrapping elements and, only for unresolved fields, a bounded walk of at most 3 ancestors and 200 characters.

Grouping: a `<form>` owner if present; otherwise the smallest ancestor containing the focused field, at least one other credential field or a submit-like control, and at most 40 inputs. Intent rules, in order:

| Evidence | Intent |
|---|---|
| one-time-code field, or 4–8 adjacent single-character inputs | one-time code |
| two or more password fields with a current-password signal, or three password fields | change password |
| `new-password` token, or two password fields without a current signal, or a sign-up action | sign-up |
| one password field, or a username field with a sign-in or next action | sign-in (possibly identifier step) |
| card number or two other card signals | payment |
| three or more identity kinds | identity |

`explain()` returns the signal list for tests and for a "why not?" view in options. It never includes values.

### 8. Fill strategies

The isolated world matters here: page frameworks patch `value` on their own JavaScript wrappers, and the content script's wrapper is separate. Setting `value` from the isolated world uses the browser's native setter and leaves a framework's tracker holding the old value, so the following `input` event is seen as a real change.

| Order | Strategy | Steps | Used for |
|---|---|---|---|
| 1 | `native` | focus → native setter → `InputEvent("input", {bubbles, composed, inputType: "insertReplacementText"})` → `change` → restore focus or blur | Most sites and all six framework families |
| 2 | `insertText` | focus → select all → `document.execCommand("insertText")` | Sites that require trusted events; editable content |
| 3 | `keystroke` | per character: `keydown`, `beforeinput`, set, `input`, `keyup` | Masked inputs, split code boxes |

After each strategy the script waits one microtask and one animation frame, then reads the field back. A mismatch moves to the next strategy; formatting-only differences (spaces in card numbers) count as success. `composed: true` lets events cross shadow boundaries for Lit and Stencil. A `blur` is always produced eventually so that lazy and on-blur bindings commit. `execCommand` is deprecated but remains the only way to produce trusted input without debugger privileges; it is isolated in one module.

`<select>`: exact value, then normalized option text, then month/country tables; more than one match means skip. Passwords longer than `maxlength` are skipped with `TooLong`.

### 9. Target decision table

Evaluated in the background at `fill/ready`, using only browser-supplied sender data.

| Condition | Login | Card |
|---|---|---|
| Opaque origin, or scheme other than `http(s)` | Refuse | Refuse |
| HTTP page (not loopback) | Saved for HTTPS: popup with warning only. Saved for HTTP: allow | Refuse |
| Top document, item matches origin | Allow | Allow |
| Frame same-site with top, item matches frame | Allow | Allow |
| Cross-site frame on allowlist for this purpose | Allow if the item matches the frame | Allow permitted kinds |
| Cross-site frame not on allowlist | Confirm in extension UI naming both sites, if the item matches the frame | Same confirmation |
| Item does not match the frame's origin | Refuse | n/a |

URI matching is `match_uris` in WASM, so extension and native clients agree. `scheme_downgrade` and `exact_host_match` from its result drive the warning and the subdomain hint.

**Split card frames:** when the user picks a card in one frame, the background asks the other frames of the same tab and the same provider host to prepare. Each runs its own check and receives only the kinds it declared.

### 10. Visibility gate

A field passes if all hold at `fill/ready` time:
1. Connected, not `disabled` or `readonly`, box at least 8×8 CSS px.
2. `checkVisibility({ opacityProperty, visibilityProperty, contentVisibilityAuto })` is true where supported, and multiplied ancestor opacity is at least 0.1.
3. The intersection of its box with all clipping ancestors and the scrollable page area keeps at least half of its area. Merely being scrolled out of view is acceptable.
4. After scrolling into view, hit-testing at the center and four inner points reaches the field, its label or its shadow host on at least three points.
5. No `clip-path`, `mask` or `filter` on it or an ancestor that hides it.

A cross-origin frame cannot prove its own visibility from inside, so where IntersectionObserver v2 exists it is used in frames as well. Otherwise the cross-site confirmation step covers it.

### 11. Inline menu and clickjacking model

**Host.** `<oriel-{8 random letters} popover="manual">` with a closed shadow root containing one `<iframe>`. Inline `!important` styles on the host defeat author styles. It is appended to `documentElement`, or **inside the topmost open modal dialog**, because everything outside a modal dialog is inert. The page can still remove it, which only closes the menu.

**Session token.** The background issues `{token, tabId, port, fieldRef, origin}`. The content script posts the token to the frame with the extension origin as `targetOrigin`; the frame presents it over its own Port, and the background confirms the frame belongs to the same tab. A page embedding the menu document has no token and sees nothing. `use_dynamic_url` SHOULD be enabled where it works, to make extension detection harder.

**Position.** Floating UI `computePosition` with `flip`, `shift` and `size`, applied as `translate3d(x, y, 0)` with integer pixels, at most once per animation frame. The menu has **no opacity, scale or filter animation**: Chromium's visibility tracking reports such elements as not visible, and the arming delay would start late.

**Keyboard.** Capture-phase `keydown` on `window` in the content script, trusted events only, active only while the menu is open. Navigation is forwarded over the menu session. Focus stays in the field. Keyboard activation passes the same arming and visibility checks as the pointer, since a page can also ask users to press Down and Enter over an invisible menu.

**Defense layers.**

| Attack | Defense |
|---|---|
| Transparent or filtered host, `html` or `body` | Top layer escapes ancestor effects; inline `!important`; tamper guard |
| Overlay with `pointer-events: none` drawn above the menu | IntersectionObserver v2 (`trackVisibility: true, delay: 100`) **inside the frame**, where the page cannot forge it |
| Same attack without IOv2 (Firefox, Safari) | Host re-promoted to the top of the top layer on pointer entry; hit-test at 9 points with a user-origin probe style forcing `pointer-events: auto`; computed-style walk; anything uncertain means popup completion |
| Menu moved under a moving pointer | 300 ms arming, restarted by movement over 8 px relative to the field |
| Partial clicks and drags | Trusted `pointerdown` and `pointerup` on the same option, both armed |
| Rapid style toggling | 500 ms lockout per relevant mutation; closes after 3 in 10 s |
| Replaced or fake menu | A fake menu holds no data and can release nothing. The page learns only what the user types into it |

The tamper guard compares computed style before and after a mutation (`opacity, visibility, display, transform, filter, clip-path, mask, mix-blend-mode, zoom, content-visibility`), so ordinary class changes cause no lockout.

**Go/no-go on Firefox and Safari.** Task 5.5 tests the fallback against the full clickjacking set before any menu UI depends on it. If a fixture still succeeds in a browser, that browser ships with the menu as a chooser that hands completion to the toolbar popup. The zero-tolerance gate is not relaxed.

### 12. Cross-repo contract additions (settled with Backend Master)

All seven cross-repo contracts below have been **accepted and incorporated** into `p1-core-crypto-protocol`, `p2-self-hosted-server`, and `p7-agent-blind-secrets`:

| # | Provided by | Contract | Unblocks | Status |
|---|---|---|---|---|
| CR-1 | `@oriel/core-wasm` | `encrypt_item(handle, item_json, ctx) -> Uint8Array` for save, update, passkeys and generator history | 2.6, 6.x | Settled in `p1` |
| CR-2 | `@oriel/core-wasm` | `opaque_register_start/finish`, `opaque_login_start/finish` | 2.5 | Settled in `p1` |
| CR-3 | `@oriel/core-wasm` + `oriel-ipc-proto` | Extension as a Noise-XX hybrid endpoint (`oriel-nm-host` is a blind relay): `bridge_identity_create`, `bridge_handshake_step`, `bridge_seal`, `bridge_open`, `bridge_fingerprint` | 8.x | Settled in `p1` |
| CR-4 | `@oriel/core-wasm` | `verify_agent_grant(grant, principal_keys, now, target) -> Result<GrantScope, PolicyError>` | 8.6 | Settled in `p1` |
| CR-5 | `oriel-ipc-proto` & `p7` | `fill/open { v, request_id, item_id, uri, expires_at }` and canonical `agent/fill` request/result (`filled_field_kinds`, `exposure`) | 8.5, 8.6 | Settled in `p1` & `p7` |
| CR-6 | `@oriel/core-wasm` & `oriel-domain` | Explicit `user_verified: bool` input on `webauthn_create` and `webauthn_get` controlling the `UV` bit | 7.x | Settled in `p1` |
| CR-7 | `oriel-server` | Single-use 30 s device-bound WebSocket ticket via `POST /api/v1/sync/ws-ticket` -> `GET /api/v1/sync/ws?ticket=<opaque>` | 2.7 | Settled in `p2` |

Four more came up while the bridge and agent fills were built. CR-8 and CR-9 are released in `oriel-core` v0.3.0. **CR-10 and CR-11 are not agreed yet** and need the Backend Master:

| # | Provided by | Contract | Until then |
|---|---|---|---|
| CR-8 | `oriel-ipc-proto`, `@oriel/core-wasm`, `p5` | `unlock/request` carries `response_key`, an X-Wing public key that is new for every request. `sealed_session_blob` in `unlock/response` is sealed to it: `seal_unlock_session` on the desktop, `bridge_unlock_start` and `bridge_unlock_finish` in the extension. `account_id` next to it names the account, only so that the extension can tell another account from a damaged answer | Released in `oriel-core` v0.2.0, `account_id` in v0.3.0, and used by the extension. The desktop app (`p5`) still needs its side |
| CR-9 | `oriel-core`, `p5` | Message 1 commits to the identity and a random nonce of the extension, and message 3 opens the commitment. The five words depend only on that and on message 2, so nobody can vary message 3 until they match. `bridge_handshake_start` takes the identity. **Both sides must allow only one handshake per pairing**, or an attacker repeats it with one side until its words match those of the other | Released in `oriel-core` v0.2.0 and used by the extension, which closes S-1 there. The desktop app (`p5`) still needs its side before release |
| CR-10 | `oriel-domain`, `p7` | In a grant: whether `fill-only` is allowed, and whether a browser under automation is forbidden. Also confirm that the **desktop app** signs grants with the identity key that the pairing pins, and not the agent with its own | `fill-only` is always refused, `AutomationControlled` never happens, and grants of any other key are refused |
| CR-11 | `oriel-ipc-proto` | `request_id` in `agent/fill-result`, and a message that says that the user has stopped all agents | Answers come in the order of the requests, and the desktop app learns of the stop from the next `PolicyDenied`. The spec's "the desktop is informed" is met only in that way |

`oriel-server` has the audit endpoint for agents, but its router is not mounted yet. Entries wait on the device.

**Why CR-3 matters:** `p1` describes the Noise channel between desktop, native host and agent. If it ends at the native host, that process sees the unlocked session in plaintext, and the five words cannot vouch for the extension. The design needs the extension to be the endpoint and the host to be a relay. Fallback if CR-3 is refused: unlock-with-desktop and agent fill are deferred; launcher open-and-fill, which carries no secret, still ships.

### 13. Passkeys

```text
page ─► shim (MAIN) ─► MessagePort ─► bridge (isolated) ─► Port ─► background ─► WASM
          │ saved native create/get                          │ origin from sender, PSL check
          └◄────────── fallback on refusal, timeout, dead context ┘ prompt in extension UI
```

- The shim captures `navigator.credentials.create/get`, `AbortController` and `Promise` at `document_start` and replaces only the two methods. One `MessageChannel` handshake is accepted per document. The handshake is **not a secret**: a page that hijacks it only impersonates itself.
- The isolated half is a script of its own, not part of `content`: sites ask for passkeys while they load, before `document_idle`, and `content` has no room left. The handshake waits for the first request, so other pages see no message.
- The bridge checks the permissions policy, because only the document knows it. Firefox does not expose it, so frames of other origins go to the native implementation there.
- `clientDataJSON` is built in the background from the browser-reported origin, with `crossOrigin` and `topOrigin` set for frames.
- Conditional UI: the shim starts the native conditional request alongside ours with its own `AbortController`. Whichever completes first aborts the other.
- If the user cancels our prompt, the site gets `NotAllowedError`. A second dialog from the browser would ask somebody who has just said no. "Use another device" and declining to unlock lead to the native implementation.
- The browser may suspend the background while a conditional request waits. The isolated half keeps the request and sends it again when a field with `webauthn` gets the focus.
- `isConditionalMediationAvailable()` and `getClientCapabilities()` keep the native answers where present, so sites do not see capabilities appear and vanish.
- `chrome.webAuthenticationProxy` was rejected: it is built for remote desktops, takes over all requests, allows one extension at a time and has no conditional or per-request native fallback.

### 14. Desktop bridge and agent fill

`agent/fill`, aligned with `p7-agent-blind-secrets` (`browser_fill_credential`):

```ts
type AgentFillRequest = {
  v: 1; request_id: string; pk_ref: string; item_id: string;     // desktop resolves pk_ref -> item_id
  fields: FieldKind[]; target_tab_selector: { active: true } | { origin: string } | { tab_id: number };
  policy: "fill-and-submit" | "fill-only";
  grant: SignedAgentGrant;                                       // principal, item scope, allowed_etld1, ops, expiry, max_uses
};
type AgentFillResult =
  | { ok: true; origin: string; title?: string; filled_field_kinds: FieldKind[]; submitted: boolean; exposure: "dom-readable" }
  | { ok: false; code: "OriginMismatch" | "PolicyDenied" | "VaultLocked" | "TargetNotFound" | "TargetAmbiguous"
        | "GrantExpired" | "UntrustedPeer" | "NoticeBlocked" | "AutomationControlled" | "FieldsNotFound" };
```

Order of checks: channel → grant signature and expiry → operation and item scope → use counter → tab → frame origin against `allowed_etld1` **and** the item's rules → notice visible → prepare → decrypt → fill → submit → clear after 2 s → audit. The extension verifies the grant itself; the desktop's approval is necessary but not sufficient.

- Submitting and clearing run in a function that the background puts into the page only for an agent fill. The content script has no room left and would carry it on every page.
- An agent never gets an item that asks for the master password. Asking the user in the name of an agent would teach them to type it on request.
- The notice has to prove that it is visible before anything is decrypted, so a fill works only in a tab that is in front. Firefox and Safari can prove only that it lies within the page.
- The page title in a result is from before the fill, so the page cannot put a value into it.
- "Open and fill" needs access to all sites. In the minimal mode the page opens, and the user fills it from the toolbar button.

**Limitation, stated to users:** once a value is in an input, any script in that page can read it. An agent that also drives the browser with script evaluation or DevTools can do the same. Fill-and-submit shortens the window; it does not close it. `navigator.webdriver` detects declared automation only and is treated as a hint.

### 15. Save detection

Triggers: `submit`; Enter or a submit-like click in a credential group; password fields disappearing after such an action. Success is inferred when the group disappears or the page navigates and no password field with the same shape returns within 3 s. An unclear outcome shows the prompt with "Did this work?" wording. Candidates sit in `storage.session` keyed by tab, expire after 2 minutes, and are removed on lock. Comparison with existing items happens in the background, where the username is matched case-insensitively and the password exactly.

### 16. Performance design

- The menu frame is created empty in idle time when the startup probe finds a likely login field, which is how focus-to-menu stays under 50 ms. A field that the probe misses pays frame creation once; the perf gate reports first-open and warm-open separately and applies the 50 ms budget to both.
- Popup: static HTML shell, summaries requested in parallel with script load, virtualized list, no icon blocking.
- Decrypted summaries are cached in background memory and indexed by registrable domain; focus lookups never decrypt the vault.
- Bulk decryption runs in chunks that yield between batches.

### 17. Test architecture

- **Batch format.** `test/fixtures/<category>/<batch>.fixture.ts` holds several small cases `{ id, lang, html, expect }`. The runner materializes each to `index.html` + `expect.json` and serves it. This keeps many cases inside the 5-file delegation limit.
- **Origins.** A local server maps `*.pk.test` hosts with a test certificate, so cross-origin, subdomain and public-suffix cases use real origins (`oriel-core` has a debug-only PSL hook for `oriel.test`).
- **Runners.** Classifier: Vitest browser mode with real layout. End to end: Playwright with Chrome for Testing; Puppeteer BiDi with Firefox. Clickjacking uses real input events from the browser driver, never dispatched events, 20 repetitions each.
- **Holdout.** Written from the spec by an implementer who does not work on the engine, kept in `test/holdout/`, and excluded from every engine brief's readable files.

```jsonc
// expect.json
{ "id": "de-login-03", "lang": "de", "intent": "sign-in",
  "fields": { "#benutzer": "username", "#kennwort": "currentPassword", "#suche": "mustNotFill" },
  "steps": ["username", "currentPassword"], "submitState": { "user": "u@oriel.test", "pass": "…" } }
```

### 18. Alternatives considered

- **UI framework in the content script:** rejected on size, on per-page startup cost, and because it would put vault data in the page's DOM.
- **Menu drawn directly in a closed shadow root without a frame:** rejected; a page can patch `attachShadow` before the script runs, and data would live in the page process.
- **Machine-learned classifier:** rejected; not explainable, hard to gate, larger.
- **Static `<all_urls>` content scripts:** rejected in favor of registration after consent. Cost: one more onboarding prompt.
- **Auto-fill on load as an opt-in:** rejected; it turns any injected script on a saved site into a credential leak without user action.

## Risks / Trade-offs

- **Firefox data-use declaration.** `required: ["none"]` holds because oriel collects nothing and the only destination is a server the user runs. AMO could still read syncing encrypted vault data as transmitting authentication data. *Mitigation:* task 9.6 asks AMO before the first listed submission; the fallback is declaring `authenticationInfo`, which changes the install prompt, not the architecture.
- **No IntersectionObserver v2 in Firefox and Safari.** *Mitigation:* section 11 go/no-go with popup completion as the safe outcome.
- **`execCommand` removal by browsers.** *Mitigation:* isolated, last-but-one strategy, covered by fixtures in every browser so removal is noticed in pre-release channels.
- **Argon2id at 64 MiB in a suspended-prone background.** *Mitigation:* rehydration avoids repeated derivation; CI measures unlock on all three engines.
- **Full mode needs a broad permission prompt.** *Mitigation:* requested in context with an explanation; minimal mode stays useful.
- **Arming delay feels slow to experts.** *Mitigation:* it runs while the user is still reading; the shortcut has no menu and no delay.
- **Accuracy on real sites differs from fixtures.** *Mitigation:* holdout set, a fixture for each defect, and an opt-in "copy redacted form structure" action for bug reports that the user reviews and sends manually.
- **Contract additions arrive late.** *Mitigation:* interfaces are mocked behind `src/vault` and `src/bridge`; section 12 lists what ships without them.
