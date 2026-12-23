# Tasks

> **Delegation rule:** The Frontend Master (`claudeAgent/claude-opus-5-5`) implements `[MASTER-ONLY]` tasks directly. `[DELEGATE: pi-deepseek]` goes to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`; `[DELEGATE: vibe-deepseek]` goes to `acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017`.
> **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`
> Every delegated task is capped at 300 changed lines and 5 files, excluding files under `generated/`. All paths are in the `oriel-design` repository.

## 1. Repository Foundation

- [x] 1.1 [MASTER-ONLY] Create the repository skeleton: `package.json` with exact pins (`style-dictionary` 4.4.0, `typescript` 5.9.x, `ajv`, `vitest`, `lucide-static`, `svgo`, `svg2vectordrawable`), strict `tsconfig.json`, Biome config, directory layout from design.md, and CI running install, lint, test and build. Verify: `pnpm install --frozen-lockfile && pnpm biome check . && pnpm tsc --noEmit`.
- [x] 1.2 [MASTER-ONLY] Write the JSON Schemas (2020-12, `additionalProperties: false`) in `lexicon/schema/{locale,scoring,frames,quirks,vectors}.schema.json` and the `pnpm validate` runner, with one valid and one invalid sample per schema. Verify: `pnpm vitest run schema`.

## 2. Design Tokens

- [x] 2.1 [MASTER-ONLY] Author `tokens/primitive/color.json`, `tokens/semantic/{light,dark,high-contrast}.json` and `tokens/contrast-pairs.json` with the values and pairs in design.md section 2. Verify: `pnpm tokens:lint` reports no literal semantic values, no broken alias and full mode parity (gate implemented in 2.2).
- [x] 2.2 [DELEGATE: pi-deepseek] Implement `build/lint-tokens.ts` (alias resolution, literal ban in semantic files, mode parity, required `$description`) and `build/contrast.ts` (unrounded WCAG ratio, 4.5 text, 3.0 UI, 7.0 high-contrast text, undeclared-foreground failure), with tests. Files: those two plus `test/{lint,contrast}.test.ts`. Verify: `pnpm vitest run lint contrast && pnpm tokens:lint && pnpm tokens:contrast`.
- [x] 2.3 [DELEGATE: pi-deepseek] Author `tokens/primitive/{dimension,typography,motion}.json`: 4 px spacing scale, radii, elevation, layer order, target sizes, type scale with JetBrains Mono `typography.secret`, durations and reduced-motion variants. Verify: `pnpm tokens:lint`.
- [x] 2.4 [MASTER-ONLY] Implement the Style Dictionary config and the CSS and TypeScript formats as the reference pattern, including the do-not-edit header and the normalized JSON dump. Verify: `pnpm tokens:build && pnpm vitest run format-css format-ts`.
- [x] 2.5 [DELEGATE: pi-deepseek] Implement the Rust format and the dependency-free `oriel-theme` crate following 2.4. Files: `build/formats/rust.ts`, `packages/oriel-theme/{Cargo.toml,src/lib.rs}`, `test/format-rust.test.ts`. Verify: `pnpm tokens:build && cargo clippy --manifest-path packages/oriel-theme/Cargo.toml -- -D warnings`.
- [x] 2.6 [DELEGATE: pi-deepseek] Implement the Kotlin format and Gradle package following 2.4. Files: `build/formats/kotlin.ts`, `packages/android/{build.gradle.kts,settings.gradle.kts}`, `test/format-kotlin.test.ts`. Verify: `pnpm vitest run format-kotlin && ./gradlew -p packages/android assembleRelease`.
- [x] 2.7 [DELEGATE: pi-deepseek] Implement the Swift format and `OrielDesign` SwiftPM package following 2.4. Files: `build/formats/swift.ts`, `packages/apple/Package.swift`, `test/format-swift.test.ts`. Verify: `pnpm vitest run format-swift`, and `swift build --package-path packages/apple` on the macOS CI runner.
- [x] 2.8 [DELEGATE: pi-deepseek] Implement `build/parity.ts` comparing the five normalized dumps and the `pnpm drift` command (clean regenerate plus `git diff --exit-code generated/`), with a test that injects a wrong unit. Verify: `pnpm vitest run parity && pnpm drift`.

## 3. Icons

- [x] 3.1 [MASTER-ONLY] Define `icons/registry.json` semantic names for all `oriel-domain` item types, vault states and actions, plus SVG safety rules in `build/icons/validate.ts` with rejection tests for scripts, handlers, external references and `foreignObject`. Verify: `pnpm vitest run icons-validate && pnpm icons:check`.
- [x] 3.2 [DELEGATE: pi-deepseek] Implement the sprite and standalone-SVG emitters (`build/icons/{sprite,standalone}.ts`) with per-icon 2 KB and sprite 40 KB gz limits and tests. Verify: `pnpm icons:build && pnpm vitest run icons-sprite`.
- [x] 3.3 [DELEGATE: pi-deepseek] Implement the VectorDrawable emitter and a 24 px visual comparison test with a 2 percent threshold. Files: `build/icons/vector-drawable.ts`, `test/icons-visual.test.ts`. Verify: `pnpm icons:build && pnpm vitest run icons-visual`.
- [x] 3.4 [DELEGATE: vibe-deepseek] Fill `icons/sf-symbols.json`, mapping each registry name to an SF Symbol, its minimum iOS and macOS version, and a fallback asset name. Verify: `pnpm icons:check`.

## 4. Shared Copy

- [x] 4.1 [MASTER-ONLY] Author `i18n/en.json` and `i18n/meta.json` (description, tags, `machine` flag), including all `security`-tagged strings and the exact agent-fill notice "Filled by agent via Oriel". Verify: `pnpm i18n:check --locale en`.
- [x] 4.2 [DELEGATE: pi-deepseek] Implement `build/i18n/validate.ts` (placeholder parity, plural categories, security-key coverage, coverage report) with tests. Verify: `pnpm vitest run i18n-validate`.
- [x] 4.3 [DELEGATE: vibe-deepseek] Translate `i18n/{es,fr,pt,it}.json`, marking new entries `machine: true` in the returned report. Verify: `pnpm i18n:check --locale es,fr,pt,it`.
- [x] 4.4 [DELEGATE: vibe-deepseek] Translate `i18n/{de,nl,pl,tr}.json` under the same rules. Verify: `pnpm i18n:check --locale de,nl,pl,tr`.
- [x] 4.5 [DELEGATE: vibe-deepseek] Translate `i18n/{ru,ja,zh,ko}.json` under the same rules. Verify: `pnpm i18n:check --locale ru,ja,zh,ko`.
- [x] 4.6 [DELEGATE: pi-deepseek] Implement TypeScript and Rust catalog exporters with plural tests for Polish and Russian. Files: `build/i18n/{ts,rust}.ts`, `test/i18n-{ts,rust}.test.ts`. Verify: `pnpm i18n:build && pnpm vitest run i18n-ts i18n-rust`.
- [x] 4.7 [DELEGATE: pi-deepseek] Implement Android `strings.xml` and Apple string-catalog exporters with escaping and plural tests. Files: `build/i18n/{android,apple}.ts`, `test/i18n-{android,apple}.test.ts`. Verify: `pnpm i18n:build && pnpm vitest run i18n-android i18n-apple`.
- [x] 4.8 [MASTER-ONLY] Review every `security` key in all 12 translated locales and clear its `machine` flag. Verify: `pnpm i18n:check --release` passes with no machine-marked security keys.

## 5. Autofill Lexicon

- [x] 5.1 [MASTER-ONLY] Write the normalization and scoring reference implementation (`lexicon/reference/{normalize,score}.ts`), `scoring.json`, `vetoes.json`, `locales/en.json` and `vectors/en.json` as the canonical pattern, including Turkish I folding and CJK substring matching. Verify: `pnpm vitest run lexicon-reference && pnpm validate`.
- [x] 5.2 [DELEGATE: vibe-deepseek] Add Spanish and French vocabulary and vectors: `lexicon/{locales,vectors}/{es,fr}.json`, at least 20 vectors each with 5 or more negatives. Verify: `pnpm validate && pnpm vectors --locale es,fr`.
- [x] 5.3 [DELEGATE: vibe-deepseek] Add Portuguese and Italian vocabulary and vectors under the same rules. Verify: `pnpm validate && pnpm vectors --locale pt,it`.
- [x] 5.4 [DELEGATE: vibe-deepseek] Add German and Dutch vocabulary and vectors under the same rules. Verify: `pnpm validate && pnpm vectors --locale de,nl`.
- [x] 5.5 [DELEGATE: vibe-deepseek] Add Polish and Russian vocabulary and vectors under the same rules. Verify: `pnpm validate && pnpm vectors --locale pl,ru`.
- [x] 5.6 [DELEGATE: vibe-deepseek] Add Japanese and Chinese (Simplified and Traditional forms) vocabulary and vectors under the same rules. Verify: `pnpm validate && pnpm vectors --locale ja,zh`.
- [x] 5.7 [DELEGATE: vibe-deepseek] Add Korean and Turkish vocabulary and vectors under the same rules, including `İ/ı/I/i` cases. Verify: `pnpm validate && pnpm vectors --locale ko,tr`.
- [x] 5.8 [MASTER-ONLY] Author the payment and SSO entries in `frames.json` with evidence URLs and review dates, and the semantic validator (PSL breadth check, payment-kind restriction, 365-day expiry) with rejection tests. Verify: `pnpm vitest run frames && pnpm validate --release`.
- [x] 5.9 [MASTER-ONLY] Create `quirks.json` with its semantic validator (fixture and issue required, regex length and backtracking checks, security-property rejection tests). Verify: `pnpm vitest run quirks && pnpm validate`.
- [x] 5.10 [DELEGATE: pi-deepseek] Implement the precompiled content-script form and size gates (12 KB gz content form, 60 KB gz full package) with an equivalence test against the reference scorer. Files: `build/lexicon/compile.ts`, `test/lexicon-compile.test.ts`, `size-limit.json`. Verify: `pnpm lexicon:build && pnpm vitest run lexicon-compile && pnpm size`.

## 6. Release Integration

- [x] 6.1 [DELEGATE: pi-deepseek] Implement the tag-driven release workflow publishing all ecosystem packages under one version with a SHA-256 manifest and a SemVer break check for removed tokens, icons and keys. Files: `.github/workflows/release.yml`, `build/release/{semver-check,checksums}.ts`, `test/semver-check.test.ts`. Verify: `pnpm vitest run semver-check && pnpm release:dry-run`.
- [x] 6.2 [MASTER-ONLY] Run the full gate from a clean clone and tag `v0.1.0`. Verify: `pnpm validate --release && pnpm tokens:contrast && pnpm drift && pnpm vitest run && pnpm size` all pass, and one sample consumer per language resolves the published package by checksum.
