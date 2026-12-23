# Spec Delta

## Purpose
Define the shared, deterministic data that classifies form fields in 13 languages, vetoes unsafe or irrelevant fields, and lists reviewed cross-origin frames and site quirks for the browser extension and Android autofill.

## ADDED Requirements

### Requirement: Thirteen-Language Field Vocabulary
The lexicon SHALL provide strong and weak keywords for every supported field kind in `en, es, de, fr, pt, it, nl, pl, ru, ja, zh, ko, tr`. Field kinds MUST cover login, new password, one-time code, payment card, identity and API-key fields and map to `oriel-domain` field names.

#### Scenario: Locale lacks a required field kind
- **WHEN** the Turkish lexicon has no strong keyword for the current-password kind
- **THEN** schema validation fails and names the locale and field kind

#### Scenario: Keyword is ambiguous across kinds
- **WHEN** the same strong keyword is listed for two field kinds in one locale
- **THEN** validation fails unless one of the entries is demoted to weak

### Requirement: Deterministic Text Normalization
The lexicon SHALL specify one normalization procedure: Unicode NFKC, locale-independent case folding with Turkish dotted and dotless I folded to `i`, separator and camelCase splitting, and optional diacritic removal. Latin and Cyrillic keywords MUST match on token boundaries; Chinese, Japanese and Korean keywords MUST match as substrings.

#### Scenario: Token boundary prevents a false match
- **WHEN** a field label is "Compass direction" and the lexicon contains the keyword "pass"
- **THEN** the label does not match the password kind

#### Scenario: Attribute styles normalize identically
- **WHEN** the attributes `userName`, `user_name`, `USER-NAME` and `user name` are normalized
- **THEN** all four produce the tokens `user` and `name`

#### Scenario: Japanese label without separators
- **WHEN** a label reads "ログインパスワードを入力"
- **THEN** the keyword "パスワード" matches as a substring

### Requirement: Shared Scoring Weights
The lexicon package SHALL publish the integer signal weights, acceptance thresholds and tie-break order used by classifiers. Scoring MUST use integers only, MUST NOT depend on iteration order, locale settings, time or randomness, and MUST carry its own data version.

#### Scenario: Two runtimes classify the same input
- **WHEN** the TypeScript and Kotlin classifiers score every conformance vector
- **THEN** both return the same field kind and the same integer score for each vector

### Requirement: Hard Negative Vetoes
The lexicon SHALL list veto vocabularies for search, captcha, coupon, newsletter, quantity, amount, comment and decoy fields. A veto MUST override any positive score, except that a standards-compliant `autocomplete` credential token overrides a purely lexical veto and never overrides a visibility or decoy veto.

#### Scenario: Newsletter email field
- **WHEN** an email input sits in a form labelled "Subscribe to our newsletter" with no password or sign-in signal
- **THEN** the field is vetoed and no credential kind is returned

#### Scenario: Explicit autocomplete token beside veto wording
- **WHEN** a visible input declares `autocomplete="username"` and its label includes the word "search"
- **THEN** the lexical veto is overridden and the field classifies as username

### Requirement: Reviewed Cross-Origin Frame Allowlist
The package SHALL publish an allowlist of cross-origin payment and single sign-on frames. Each entry MUST state the exact frame host, the purpose, the permitted field kinds, a public evidence URL and a review date. Wildcards broader than one registrable domain MUST be rejected, and payment entries MUST NOT permit login fields.

#### Scenario: Overly broad entry
- **WHEN** an entry uses a public suffix, a bare `*`, or a host pattern spanning several registrable domains
- **THEN** validation fails

#### Scenario: Payment frame asks for a password kind
- **WHEN** an entry with purpose `payment` lists the current-password kind
- **THEN** validation fails

#### Scenario: Entry review has lapsed
- **WHEN** an entry was last reviewed more than 365 days before the release date
- **THEN** the release check fails until the entry is re-reviewed or removed

### Requirement: Declarative Site Quirks
`quirks.json` SHALL hold per-site corrections as declarative data limited to field hints, ignored fields, fill strategy, event sequence, submit target and step hints. Quirks MUST NOT contain executable code and MUST NOT relax origin, scheme, visibility, frame or user-gesture checks.

#### Scenario: Quirk attempts to weaken a security gate
- **WHEN** a quirk contains an unknown property such as `skipVisibilityCheck`
- **THEN** schema validation rejects the file, because unknown properties are not allowed

#### Scenario: Quirk without a regression fixture
- **WHEN** a quirk entry has no linked fixture identifier and issue reference
- **THEN** validation fails

### Requirement: Conformance Vectors
The package SHALL ship language-neutral conformance vectors containing input attributes, expected normalized tokens, expected field kind, expected score and expected veto. At least 20 vectors per locale MUST exist, of which at least 5 are negative cases.

#### Scenario: Vocabulary change alters existing behavior
- **WHEN** a keyword change alters the expected result of any existing vector
- **THEN** CI fails until the vector is changed in the same pull request, making the behavior change reviewable

### Requirement: Compact Bundled Distribution
The lexicon SHALL be bundled with each client release and MUST NOT be fetched at runtime. The minified package for all 13 locales, allowlists and quirks MUST be at most 60 KB gzipped, and a precompiled form for content scripts MUST be at most 12 KB gzipped.

#### Scenario: Content-script budget exceeded
- **WHEN** added vocabulary makes the precompiled content-script form exceed 12 KB gzipped
- **THEN** the size gate fails and reports the size per locale
