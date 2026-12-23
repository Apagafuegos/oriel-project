# Spec Delta

## Purpose
Define the shared icon set and localized copy catalogs so that item types, security states and prompts look and read the same on the extension, desktop, Android and Apple clients.

## ADDED Requirements

### Requirement: Canonical Icon Registry
The system SHALL maintain one registry mapping semantic icon names (for example `item.login`, `item.passkey`, `state.locked`) to a Lucide master SVG or a first-party SVG. Clients MUST reference the semantic name only, and every vault item type in the `oriel-domain` schema MUST have an icon.

#### Scenario: Item type without an icon
- **WHEN** the item type list gains a type that has no registry entry
- **THEN** the icon check fails and names the missing semantic icon

#### Scenario: Upstream icon renamed
- **WHEN** a pinned Lucide upgrade removes or renames a source glyph used by the registry
- **THEN** the build fails instead of emitting an empty or substituted icon

### Requirement: Per-Platform Icon Outputs
The pipeline SHALL emit an SVG sprite for the extension, individual SVGs for GPUI embedding, Android VectorDrawables, and an SF Symbols map with minimum OS versions and a bundled fallback asset. All outputs MUST come from the same registry entry and inherit the current text color.

#### Scenario: SF Symbol unavailable on a supported OS
- **WHEN** a mapped SF Symbol requires a newer OS than iOS 17 or macOS 14
- **THEN** the map marks it unavailable and points to the bundled fallback asset for that icon

#### Scenario: Rendered shapes diverge
- **WHEN** the visual regression test renders each icon from the sprite, the standalone SVG and the VectorDrawable at 24 px
- **THEN** each pair differs in no more than 2 percent of pixels

### Requirement: Safe SVG Content
Every published SVG MUST be free of scripts, event handlers, `foreignObject`, external references, embedded raster images and `style` elements. Each optimized icon SHALL be at most 2 KB and the whole sprite at most 40 KB gzipped.

#### Scenario: Unsafe vector submitted
- **WHEN** a source SVG contains an `onload` attribute or an external `href`
- **THEN** the pipeline rejects the file and publishes nothing

### Requirement: Shared Copy Catalog
Shared user-facing strings SHALL live in ICU MessageFormat catalogs with English as the source language and a translator description on every key. The catalogs MUST cover item types, lock and unlock states, autofill prompts, clipboard notices, agent-fill notices and canonical error names used by more than one client.

#### Scenario: Translation drops a placeholder
- **WHEN** the German string for `fill.confirm.crossOrigin` omits the `{frameHost}` placeholder present in English
- **THEN** catalog validation fails and names the locale, key and missing placeholder

#### Scenario: Agent-fill notice stays identical
- **WHEN** any client shows the agent-fill notice in English
- **THEN** the text comes from the shared key and reads "Filled by agent via Oriel"

### Requirement: Locale Coverage and Fallback
Catalogs SHALL exist for `en, es, de, fr, pt, it, nl, pl, ru, ja, zh, ko, tr`. Security-critical keys MUST be translated in every locale before release. Other missing keys SHALL fall back to English and MUST be listed in a published coverage report.

#### Scenario: Security-critical key is untranslated
- **WHEN** a release candidate lacks the Polish translation of a key tagged `security`
- **THEN** the release check fails

#### Scenario: Non-critical key is untranslated
- **WHEN** a non-critical key is missing in Korean
- **THEN** the build succeeds, consumers receive the English text and the coverage report lists the key

### Requirement: Platform Catalog Exports
The catalogs SHALL be exported as typed TypeScript messages, Android `strings.xml` resources, an Apple string catalog and a Rust lookup table, preserving plural rules and escaping for each platform.

#### Scenario: Plural-sensitive message
- **WHEN** the message `import.itemsImported` is rendered in Polish and Russian for counts 1, 2 and 5 on each platform
- **THEN** each platform selects the correct plural category and returns the same text
