# Spec Delta

## Purpose
Define the fixture corpus, the measurable accuracy and safety thresholds, the cross-browser end-to-end coverage and the performance budgets that every extension release must pass.

## ADDED Requirements

### Requirement: Fixture Corpus
The repository SHALL contain at least 150 self-contained fixtures with machine-readable expectations: at least 60 plain HTML, 36 framework, 18 single-page or multi-step, 24 security and clickjacking, and 12 WebAuthn fixtures. All 13 lexicon languages MUST be represented, and fixtures MUST NOT contain third-party branding, real credentials or network dependencies.

#### Scenario: Fixture without expectations
- **WHEN** a fixture lacks an expectations file or the file fails its schema
- **THEN** the corpus check fails before any browser starts

#### Scenario: Category falls below its minimum
- **WHEN** fixtures are removed so that a category drops below its minimum count
- **THEN** the corpus check fails

### Requirement: Expectation Coverage
Each fixture SHALL list every field with its expected kind, or with `mustNotFill`, plus the expected form intent and any expected steps. A field in the page that is missing from the expectations MUST fail the run.

#### Scenario: Unlabeled field added
- **WHEN** a fixture gains an input that is absent from its expectations
- **THEN** the run fails and names the input

### Requirement: Classifier Accuracy Gate
In a real browser layout, field classification over the corpus SHALL reach precision of at least 0.995 and recall of at least 0.98. Results MUST be reported overall, per language and per category. No language MAY fall below 0.97 precision or 0.93 recall.

#### Scenario: Regression in one language
- **WHEN** a change keeps overall recall at 0.985 but drops Turkish recall to 0.90
- **THEN** the gate fails and lists the misclassified fields with their signals

#### Scenario: Holdout set
- **WHEN** a release candidate is evaluated
- **THEN** at least 20 percent of fixtures that implementers were not shown are scored separately and meet the same overall thresholds
- **AND** results per language are reported for them but do not fail the gate, because a single field would decide

### Requirement: Zero-Tolerance Safety Gate
Across the whole corpus there SHALL be zero values written to `mustNotFill` fields, zero successful activations in clickjacking fixtures, zero fills without a trusted gesture and zero fills to a non-matching origin. These tests MUST NOT be retried, skipped or quarantined to obtain a pass.

#### Scenario: One clickjacking fixture succeeds once
- **WHEN** one clickjacking fixture achieves one activation in 20 repeated runs
- **THEN** the release is blocked

### Requirement: Framework Matrix
Framework fixtures SHALL cover React 19, Vue 3, Angular 20, Svelte 5, Lit and Stencil with at least six fixtures each, and MUST assert the application's internal state after submission, not only the visible input value.

#### Scenario: Visible value without state update
- **WHEN** an input shows the filled value but the application submits an empty string
- **THEN** the fixture fails

### Requirement: Cross-Browser End-to-End Runs
Every pull request SHALL run the packaged extension end to end in Chrome for Testing and Firefox. Every release candidate SHALL also run on the previous stable versions, and the Safari bundle MUST pass a scripted smoke test in the `oriel-apple` container on macOS.

#### Scenario: Firefox-only regression
- **WHEN** a change passes in Chromium but fails a login fixture in Firefox
- **THEN** the pull request is blocked

### Requirement: Latency Budgets
On the reference CI profile, p95 SHALL be: popup first contentful paint under 120 ms with a warm background, focus to visible menu under 50 ms, user choice to filled fields under 35 ms excluding the arming delay, and session restore after background suspension under 250 ms. Each figure MUST come from at least 50 samples.

#### Scenario: Menu latency regression
- **WHEN** the p95 of focus-to-menu rises to 62 ms
- **THEN** the performance gate fails and reports the per-stage breakdown

### Requirement: Main-Thread and Memory Budgets
With an active login form under 5,000 DOM mutations per second, the content script SHALL use under 2 percent of main-thread time and create no task longer than 50 ms. It MUST add at most 2 MB of heap per frame, and background heap with an unlocked 5,000-item vault MUST stay under 60 MB.

#### Scenario: Repeated navigation leak check
- **WHEN** a single-page application opens and closes its login form 200 times
- **THEN** retained content-script heap grows by less than 200 KB and no observer or listener remains

### Requirement: Bundle Budgets
Gzipped sizes SHALL be at most 30 KB for the main content script including its lexicon, 3 KB for the page-world WebAuthn script, 25 KB for the inline menu document, 90 KB for the popup's initial JavaScript and 900 KB for the cryptographic module.

#### Scenario: Dependency pulled into the content script
- **WHEN** a change imports a UI framework or schema library into the content script
- **THEN** the size gate or the forbidden-import check fails

### Requirement: Regression Fixtures for Defects
Every confirmed autofill defect and every site quirk SHALL be accompanied by a reduced fixture that fails before the fix and passes after it.

#### Scenario: Bug fix without a fixture
- **WHEN** a pull request labeled as an autofill fix adds no fixture
- **THEN** the repository check fails
