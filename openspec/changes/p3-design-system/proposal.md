# Proposal

## Why

Oriel (`oriel`) ships five client surfaces in four languages (TypeScript, Rust, Kotlin, Swift). Without one versioned source for colors, type, icons, copy and autofill vocabulary, each client re-derives them: contrast regresses silently, and the extension and Android classify the same login form differently. This change creates that source before any client UI is built.

**Target repository:** `oriel-design` (independent repository, no monorepo). **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`). **Priority phase:** 3 (may overlap late Phase 2).

## What Changes

- Introduce the **`oriel-design`** repository publishing data and generated constants only (no UI components, no runtime framework).
- **Tokens:** W3C DTCG JSON for color, typography, spacing, radii, elevation, motion and z-order, in light, dark and high-contrast modes. Slate-blue palette anchored on `#1e4258`, with every declared foreground/background pair contrast-checked in CI.
- **Generated outputs:** Style Dictionary v4 emits CSS custom properties, TypeScript, Rust, Kotlin and Swift, with a drift gate that fails when committed outputs differ from a clean regeneration.
- **Icons:** one Lucide-based master set converted to an SVG sprite, GPUI-embeddable SVGs, Android VectorDrawables and an SF Symbols map.
- **Copy:** shared ICU-style message catalogs for terms that must read identically on every client (security prompts, item types, error names).
- **Autofill lexicon:** 13-language field vocabulary, shared scoring weights, hard-veto lists, payment/SSO cross-origin frame allowlists, and per-site `quirks.json`, with language-neutral conformance vectors so TypeScript and Kotlin classifiers agree.

**Out of scope / deferred:** UI components (each client owns its own: `p4`–`p6`); the classifier runtime itself (`p4-browser-extension` for TypeScript, `p6-mobile-apps` for Kotlin); marketing site assets; user-customizable themes beyond light, dark and high contrast; right-to-left layout (none of the 13 launch languages needs it).

## Capabilities

### New Capabilities
- `design-tokens`: Cross-platform design tokens with verified WCAG AA contrast, generated for CSS, TypeScript, Rust, Kotlin and Swift, and protected by a drift gate.
- `icons-and-i18n`: Single icon master set with per-platform outputs, and shared localized copy catalogs with placeholder and coverage validation.
- `autofill-lexicon`: Deterministic 13-language field-classification data, veto lists, cross-origin frame allowlists, site quirks and conformance vectors shared by the extension and Android.

### Modified Capabilities

## Impact

- New repository `oriel-design`, publishing: `@oriel/design-tokens`, `@oriel/icons`, `@oriel/i18n` and `@oriel/autofill-lexicon` (npm), `oriel-theme` (Rust crate), `oriel-design-android` (Maven) and `OrielDesign` (SwiftPM), all from one SemVer tag with SHA-256 checksums.
- Consumers `oriel-extension`, `oriel-desktop`, `oriel-mobile-android` and `oriel-apple` pin an exact version and checksum.
- No dependency on `oriel-core` code; field-kind names must stay aligned with the `oriel-domain` item schema (`p1-core-crypto-protocol`).
- Blocks `p4-browser-extension` milestone M4.2 (lexicon) and the first UI task of `p5` and `p6`.
