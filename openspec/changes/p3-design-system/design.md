# Design

## Context

`pk-design` is the Priority-3 repository owned by the Frontend Master. It publishes data and generated constants; it contains no components. Its consumers are written in four languages, so the source format must be language-neutral and the outputs must be verifiably equal.

```text
pk-design/
├── tokens/
│   ├── primitive/{color,dimension,typography,motion}.json   # literals allowed only here
│   ├── semantic/{light,dark,high-contrast}.json             # aliases only
│   └── contrast-pairs.json                                  # fg -> [bg...] with role text|ui
├── icons/{registry.json,svg/,first-party/}
├── i18n/{en.json, es.json, ... tr.json, meta.json}          # meta: description + tags (security)
├── lexicon/
│   ├── locales/{en..tr}.json
│   ├── scoring.json  vetoes.json  frames.json  quirks.json
│   ├── schema/*.schema.json                                 # JSON Schema 2020-12
│   └── vectors/{en..tr}.json
├── build/                                                   # Style Dictionary config + custom formats
├── generated/{css,ts,rust,kotlin,swift}/                    # committed, drift-checked
└── packages/                                                # publish manifests per ecosystem
```

## Goals / Non-Goals

**Goals:**
- One reviewed change updates every client the same way.
- Accessibility is a build failure, not a review comment.
- The extension (TypeScript) and Android (Kotlin) classify a field identically.

**Non-Goals:**
- A shared component library: SolidJS, GPUI, Compose and SwiftUI components stay native to each client.
- Machine-learned classification. Deterministic rules can be explained, diffed and tested against a corpus.
- Remote updates of lexicon or allowlists. A remotely mutable frame allowlist would be a remotely mutable security boundary.

## Decisions

### 1. Toolchain pins
| Tool | Pin | Reason |
|---|---|---|
| `style-dictionary` | `4.4.0` (exact) | The agreed v4 line. v5 is available; moving is a separate change because custom formats must be re-verified. |
| `typescript` | `5.9.x` | Matches `pk-extension`. |
| `ajv` | `8.x` | JSON Schema 2020-12 validation. |
| `lucide-static` | exact | Source glyphs; upgrades go through the registry check. |
| `svgo`, `svg2vectordrawable` | exact | Optimization and Android conversion. |

Colors are authored as hex strings with `$type: "color"`, which Style Dictionary v4 resolves natively. The newer DTCG object form (`colorSpace`/`components`) is deferred until the v5 move.

### 2. Color values and measured contrast

Ratios below were computed with the WCAG relative-luminance formula. They are the initial content of `contrast-pairs.json`.

| Semantic token | Light | Pair, ratio | Dark | Pair, ratio |
|---|---|---|---|---|
| `surface.base` | `#ffffff` | – | `#09090b` | – |
| `surface.raised` | `#fafafa` | – | `#18181b` | – |
| `surface.subtle` | `#f4f4f5` | – | `#27272a` | – |
| `text.default` | `#09090b` | on base 19.90 | `#fafafa` | on base 19.06 |
| `text.muted` | `#52525b` | on base 7.73, subtle 7.03 | `#a1a1aa` | on base 7.76, subtle 5.81 |
| `action.primary.bg` / `.fg` | `#15803d` / `#ffffff` | 5.02 | `#22c55e` / `#052e16` | 6.54 |
| `action.primary.hover` | `#166534` / `#ffffff` | 7.13 | `#4ade80` / `#052e16` | 8.55 |
| `action.primary.pressed` | `#14532d` / `#ffffff` | 9.11 | `#16a34a` / `#052e16` | 4.52 |
| `text.brand` | `#15803d` | on base 5.02, raised 4.81, subtle 4.56 | `#22c55e` | on base 8.73, raised 7.78 |
| `border.control` | `#71717a` | on base 4.83 | `#71717a` | on raised 3.67, base 4.12 |
| `status.danger.fg` | `#b91c1c` | on base 6.47 | `#f87171` | on base 7.19, raised 6.40 |
| `status.warning.fg` | `#b45309` | on base 5.02 | `#fbbf24` | on base 11.92 |

Consequences that are easy to get wrong:
- **`#16a34a` never carries white body text** (3.30:1). It is allowed for the logo, large decorative fills and the focus glow.
- **The focus indicator is `#15803d` in light mode**, not the anchor. `#16a34a` on `#f4f4f5` lands just under 3:1. The anchor is used only for the translucent outer glow, which carries no contrast duty.
- **`#71717a` is not a light-mode text color on subtle surfaces** (4.40:1). Muted text is `#52525b`.

### 3. Generated output shape

```ts
// @pk/design-tokens
export const color: { readonly light: SemanticColors; readonly dark: SemanticColors; readonly highContrast: SemanticColors };
```
```rust
// pk-theme: no dependencies; pk-ui converts to GPUI types
#[derive(Clone, Copy, Debug, PartialEq)] pub struct Rgba8 { pub r: u8, pub g: u8, pub b: u8, pub a: u8 }
pub struct Theme { pub surface_base: Rgba8, /* … one field per semantic color */ }
pub const LIGHT: Theme; pub const DARK: Theme; pub const HIGH_CONTRAST: Theme;
```
Keeping GPUI out of `pk-theme` means GPUI version churn stays inside `pk-desktop`'s `pk-ui` crate.

CSS uses `--pk-*` custom properties. Kotlin emits `Color`, `Dp` and `TextUnit`; Swift emits `Color` with asset-free light/dark initializers. Every generator also writes a normalized JSON dump, and the parity test compares the five dumps.

### 4. Lexicon and scoring contract

```jsonc
// lexicon/locales/de.json
{ "schemaVersion": 1, "locale": "de", "script": "latin",
  "fields": {
    "currentPassword": { "strong": ["passwort", "kennwort"], "weak": ["pin"] },
    "username":        { "strong": ["benutzername", "anmeldename"], "weak": ["konto"] } },
  "actions": { "signIn": ["anmelden", "einloggen"], "signUp": ["registrieren"], "changePassword": ["passwort ändern"], "next": ["weiter"] } }
```

Field kinds: `username, email, phone, currentPassword, newPassword, confirmPassword, totp, cardholder, cardNumber, cardExpMonth, cardExpYear, cardExpCombined, cardCvv, givenName, familyName, fullName, company, addressLine1, addressLine2, city, region, postalCode, country, nationalId, apiKey, apiSecret`.

Initial `scoring.json` weights (integers):

| Signal | Weight | Notes |
|---|---:|---|
| Valid `autocomplete` credential/card token | +100 | Section and shipping/billing prefixes parsed |
| Quirk `forceField` | +100 | Still subject to all runtime security gates |
| `type=password` | +60 | Splits into current/new/confirm by form context |
| `inputmode`/`type` = `email`, `tel` | +35 | |
| Associated `<label>` / `aria-labelledby`, strong | +45 | |
| `aria-label` / `placeholder`, strong | +35 | |
| `name` / `id` token, strong | +30 | |
| Weak keyword from any source | +12 | Counted once per source |
| Nearby text within the same form group, strong | +15 | |
| Username field directly preceding an accepted password field | +25 | Structural |
| Submit-action word matches form intent | +15 | |
| `maxlength` 6–8 with numeric input mode | +20 | `totp` only |
| `readonly`, `disabled`, or `list` with options | −40 | |

Accept at `>= 60`. A margin under 10 between the top two kinds is `ambiguous`: shown on user request, never chosen for one-keystroke fill. Tie-break order is explicit autocomplete, then DOM order. These are starting values: tuning is done against the `p4` corpus and lands as reviewed changes to this file plus its vectors.

Vetoes: lexical (`search`, `captcha`, `coupon`, `newsletter`, `quantity`, `amount`, `comment`) and structural (`decoy`, evaluated by the client from visibility). Structural vetoes are absolute.

### 5. Frame allowlist and quirks schema

```jsonc
// frames.json
{ "host": "js.stripe.com", "match": "host", "purpose": "payment",
  "kinds": ["cardNumber", "cardExpCombined", "cardCvv", "postalCode"],
  "evidence": "https://…", "reviewed": "2026-12-21" }
// quirks.json
{ "id": "Q-0001", "site": "example.com", "path": "^/login",
  "fields": [{ "selector": "#loginId", "kind": "username" }],
  "ignore": ["#fake-user"], "strategy": "native|insertText|keystroke",
  "events": ["input", "change", "blur"], "submit": "button[data-login]",
  "step": "identifier|password|totp", "fixture": "quirk-0001", "issue": "#123" }
```
`match` is `host` or `registrableDomain`. `path` is compiled with a length cap and tested for catastrophic backtracking in CI. Schemas set `additionalProperties: false`.

**Evidence and review date are required** because an allowlist entry lets a cross-origin frame receive card data; the reviewer needs something to check.

### 6. Copy catalogs

Only strings used by two or more clients belong here; client-specific copy stays in the client. Keys tagged `security` (unlock, origin mismatch, agent fill, passkey, export warnings) block release when untranslated. DeepSeek-produced translations are marked `machine: true` in `meta.json`; `security` keys may not ship with that mark, so a human or Master review is always recorded.

### 7. Alternatives considered
- **Tokens Studio / Figma as source:** rejected; the source must be reviewable as text and buildable offline.
- **Lexicon in `pk-core`:** rejected; the content script cannot load WASM (it is background-only), and vocabulary changes far more often than crypto.
- **TypeScript-only lexicon:** rejected; Android would drift.

## Risks / Trade-offs

- **DTCG format evolution:** Style Dictionary v4 predates the final object color format. *Mitigation:* colors live in a single primitive file, so migration is mechanical.
- **Committed generated files create merge noise:** *Mitigation:* accepted in exchange for consumers and reviewers seeing real diffs; the drift gate makes conflicts resolvable by regeneration.
- **Machine-translated vocabulary quality:** *Mitigation:* at least 20 vectors per locale, a negative-case quota, and Master review of strong keywords.
- **Allowlist staleness:** payment providers change frame hosts. *Mitigation:* 365-day review expiry; an unknown host fails safe because the user is asked to confirm rather than being silently filled.
- **Vocabulary size against content-script budget:** *Mitigation:* 12 KB gz precompiled form (sorted token table), enforced here and again in `pk-extension`.
