# Spec Delta

## Purpose
Define the single cross-platform source of visual design tokens for every Oriel client, including the accessibility guarantees and the generated per-language outputs that clients consume.

## ADDED Requirements

### Requirement: Single DTCG Token Source
All shared visual constants SHALL be authored once as W3C Design Tokens Community Group JSON, where every token has a `$type`, a `$value` and a `$description`. Semantic tokens MUST reference primitive tokens by alias and MUST NOT contain literal values.

#### Scenario: Semantic token with a literal value is rejected
- **WHEN** a contributor sets `color.action.primary.bg` to a literal `#1e4258` instead of an alias to a primitive
- **THEN** the token lint fails and names the offending token path and file

#### Scenario: Broken alias is rejected
- **WHEN** a token references `{color.steel.750}` and no such primitive exists
- **THEN** the build exits non-zero before writing any output file

### Requirement: Brand Palette and Color Modes
The palette SHALL use `#1e4258` as brand anchor and, with white text, as the light primary action, and `#a9d0e3` with `#0d2230` text as the dark primary action, on slate neutral surfaces of the same hue. Light, dark and high-contrast modes MUST define exactly the same set of semantic token names.

#### Scenario: A mode is missing a semantic token
- **WHEN** `color.status.danger.fg` is defined in light and high-contrast but not in dark
- **THEN** the token build fails with a mode-parity error naming the token and the missing mode

#### Scenario: Primary actions resolve to the agreed values
- **WHEN** outputs are generated for light and dark modes
- **THEN** the primary action resolves to `#1e4258` on `#ffffff` text in light and `#a9d0e3` on `#0d2230` text in dark in every output language

### Requirement: Contrast Contract
Every semantic foreground SHALL be declared with each background it may sit on. CI MUST compute WCAG 2.2 contrast for every declared pair and mode, and fail below 4.5:1 for text and 3:1 for focus indicators, control borders and meaningful icons. High-contrast mode MUST reach 7:1 for text. Ratios MUST be compared unrounded.

#### Scenario: Brand anchor is misused as a text background
- **WHEN** a pair declares white body text on `#6fa3bd` (2.75:1)
- **THEN** the contrast gate fails and reports the measured ratio, the required ratio and the token pair

#### Scenario: Focus indicator on a subtle surface
- **WHEN** the light focus indicator is declared against `#f4f7f9`, `#ffffff`, `#e6edf1` and `#d3e4ed`
- **THEN** the measured ratio is at least 3:1 on every surface

#### Scenario: Undeclared pair is used
- **WHEN** a semantic foreground token has no declared background pair
- **THEN** the contrast gate fails, because unverified foregrounds are not publishable

### Requirement: Typography for Secrets and Interface Text
Typography tokens SHALL map interface text to Albert Sans (extension, desktop), Roboto Flex (Android) and SF Pro (Apple), and secret values to JetBrains Mono on every platform. Secret text styles MUST disable ligatures and keep `0/O` and `1/l/I` distinguishable.

#### Scenario: Secret rendered in the wrong family
- **WHEN** a client applies the `typography.secret` token on any platform
- **THEN** the resolved family is JetBrains Mono with ligatures disabled and a platform monospace fallback

### Requirement: Spacing, Shape and Motion Scales
The token set SHALL provide a 4 px based spacing scale, a radius scale, elevation levels, layer order and motion durations with easings. Interactive target tokens MUST be at least 24x24 CSS px for pointer clients and 48 dp / 44 pt for touch clients. A reduced-motion variant MUST exist for every motion token.

#### Scenario: Reduced motion requested by the operating system
- **WHEN** a client selects the reduced-motion variant
- **THEN** every translation and scale duration resolves to 0 ms while state changes stay visible without animation

### Requirement: Equivalent Generated Outputs
The build SHALL generate CSS custom properties, TypeScript, Rust, Kotlin and Swift outputs from the same source. A shared parity test MUST confirm that each token resolves to the same normalized value in all five outputs.

#### Scenario: Unit transform is wrong for one platform
- **WHEN** the Kotlin transform emits `radius.md` as `6.sp` instead of `6.dp`
- **THEN** the parity test fails and names the token, the platform and both values

#### Scenario: Rust output compiles without extra dependencies
- **WHEN** `oriel-theme` is compiled by a consumer that does not depend on GPUI
- **THEN** it builds with only the standard library and exposes plain color, length and duration constants

### Requirement: Drift Gate and Reproducible Releases
Generated outputs SHALL be committed and carry a do-not-edit header. CI MUST regenerate them from a clean checkout and fail on any byte difference. Releases MUST be built from a tag, publish all packages under one SemVer version and include a SHA-256 checksum manifest.

#### Scenario: Generated file edited by hand
- **WHEN** a pull request changes `OrielTokens.kt` without changing the token source
- **THEN** the drift gate fails and prints the differing file and the regeneration command

#### Scenario: Token removed in a minor release
- **WHEN** a release removes or renames a semantic token without a major version bump
- **THEN** the release check fails and lists the breaking token paths
