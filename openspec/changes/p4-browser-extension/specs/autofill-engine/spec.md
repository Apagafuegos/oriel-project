# Spec Delta

## Purpose
Define how the extension detects and classifies form fields, chooses safe targets, fills values so that modern frameworks accept them, and handles multi-step sign-in, saving, generation and non-login items.

## ADDED Requirements

### Requirement: Event-Driven Detection With No Idle Work
The content script SHALL do no polling and no page scanning beyond one startup probe of at most 1 ms while no editable field is in use. Detection MUST start from user focus, a user command or a submission event, and any page observation it starts MUST end when the form is abandoned, the menu closes with no pending step, or 30 seconds pass without relevant activity.

#### Scenario: Page without form interaction
- **WHEN** a content page without focused fields stays open for 60 seconds while changing its DOM 5,000 times per second
- **THEN** the content script holds no active observer or timer and uses no measurable main-thread time beyond its startup cost

#### Scenario: Field already focused at script start
- **WHEN** the content script starts on a page where a login field already has focus
- **THEN** the field is classified without scanning unrelated page content

### Requirement: Deterministic Weighted Classification
Fields SHALL be classified with the shared lexicon's integer weights, thresholds and tie-breaks, using autocomplete tokens, input type, labels, names, placeholders, structure and submit wording. The same DOM MUST always give the same result, and every result MUST be explainable as a list of signals without field values.

#### Scenario: Explicit autocomplete token
- **WHEN** a visible input declares `autocomplete="section-login username webauthn"`
- **THEN** it is classified as username and marked eligible for passkey suggestions

#### Scenario: Ambiguous field
- **WHEN** the two best field kinds differ by less than the published margin
- **THEN** the field is offered in the menu on user request but is excluded from shortcut filling

#### Scenario: Non-English login form
- **WHEN** a login form uses only Japanese labels and opaque `name` attributes
- **THEN** username and password fields are classified correctly from the lexicon

### Requirement: Hard Negative Vetoes
Search, captcha, coupon, newsletter, quantity, amount, comment and decoy fields SHALL be excluded regardless of positive score, following the shared lexicon's precedence rules. A vetoed field MUST NOT receive any value, including when it lies between fields that are filled.

#### Scenario: Honeypot between username and password
- **WHEN** a form contains an off-screen `email2` input between the visible username and password
- **THEN** only the visible fields are filled and the off-screen input stays empty

### Requirement: Form Intent and Grouping
Fields SHALL be grouped into logical forms with an intent of sign-in, sign-up, change-password, one-time code, payment, identity or API key, including pages without `form` elements. Current, new and confirmation passwords MUST be distinguished before any suggestion is made.

#### Scenario: Change-password page
- **WHEN** a page shows three password fields for current, new and confirmation
- **THEN** the saved password is offered only for the first, and a generated password is offered for the other two

#### Scenario: Sign-in and sign-up on one page
- **WHEN** a page contains both forms side by side
- **THEN** each form has its own intent and choosing a login fills only the sign-in form

### Requirement: Shadow DOM Traversal
Detection and filling SHALL work in nested open shadow roots on all browsers, and in closed shadow roots where the browser gives extensions access. Where closed-root access is unavailable, the extension MUST degrade to doing nothing in that root rather than filling a guessed element.

#### Scenario: Closed shadow root on a supporting browser
- **WHEN** the username and password inputs are inside a closed shadow root on Chromium or Firefox
- **THEN** both are detected and filled, and their component receives the new values

#### Scenario: Label outside the shadow root
- **WHEN** an input's label is provided by the host element or a slotted node
- **THEN** the label contributes to classification

### Requirement: Single-Page Application Support
While a form is active, the extension SHALL react to added, removed and re-rendered fields through throttled observation, and to client-side navigation without a page load. Observation MUST be limited to relevant changes and coalesced to at most one classification pass per 100 ms.

#### Scenario: Password field appears later
- **WHEN** a framework inserts the password field 2 seconds after the user submits the username
- **THEN** the field is classified within 150 ms of insertion

#### Scenario: Framework replaces an input during fill
- **WHEN** the filled input element is replaced by a re-render before the fill completes
- **THEN** the replacement is found and filled once if it passes every target check; otherwise the fill reports a partial result

### Requirement: Framework-Safe Value Setting
Filling SHALL update the page's own form state in React 19, Vue 3, Angular 20, Svelte 5, Lit and Stencil applications, and in plain HTML. After filling, the extension MUST confirm the field still holds the value; if not, it MUST try the next strategy, and MUST report failure if all strategies fail.

#### Scenario: Controlled React input
- **WHEN** a login is filled into a React 19 controlled input and the form is submitted
- **THEN** the application submits the filled value and the input does not revert on the next render

#### Scenario: Angular control updating on blur
- **WHEN** an Angular 20 reactive control uses `updateOn: 'blur'`
- **THEN** the control's value and validity update after filling

#### Scenario: Site accepts only trusted input
- **WHEN** a field discards values not produced by trusted input events
- **THEN** the text-insertion fallback fills the field and its state is retained

### Requirement: Specialized Controls
The engine SHALL fill native selects, editable content regions used as inputs, masked inputs, and one-time-code inputs split into one box per digit. It MUST respect `maxlength`, `disabled` and `readonly`, and MUST NOT truncate a password silently.

#### Scenario: Split one-time-code boxes
- **WHEN** a page has six single-character inputs for a code
- **THEN** each box receives its digit in order and the page's completion logic runs

#### Scenario: Expiry select uses names
- **WHEN** a card's expiry month is `03` and the select options read "March" or "03 - Mar"
- **THEN** the option for March is chosen by value or normalized text, and nothing is chosen if there is no unique match

#### Scenario: Password longer than the field limit
- **WHEN** a saved password has 24 characters and the field has `maxlength="16"`
- **THEN** the field is not filled and the user is told why

### Requirement: Explicit User Gesture
Credentials SHALL be filled only as a result of a trusted user action: choosing a menu option, using the popup, side panel, context menu or keyboard shortcut, confirming a desktop launcher action, or an approved agent grant. Filling on page load MUST NOT exist as a feature or setting.

#### Scenario: Page loads with exactly one match
- **WHEN** a login page loads and exactly one saved login matches
- **THEN** the toolbar badge shows the match and no field changes until the user acts

#### Scenario: Keyboard shortcut
- **WHEN** the user presses the fill shortcut and one login is the clear best match
- **THEN** it is filled, and with several equal matches the chooser opens instead

### Requirement: Exact Document Targeting
Each fill SHALL be addressed to one tab, frame and document instance. If the document changes between the user's choice and the fill, the fill MUST be cancelled. Secret values MUST be decrypted only after the target is confirmed and MUST be sent to that document only.

#### Scenario: Navigation during fill
- **WHEN** the frame navigates to another page after the user chooses an item but before values are sent
- **THEN** no value is sent to the new document and the fill reports that the target changed

### Requirement: Origin Re-Verification
Immediately before releasing values, the background SHALL re-check the target's browser-reported origin against the item's saved addresses under its match rule. Opaque origins, non-web schemes and invalid certificates known to the extension MUST be refused.

#### Scenario: Sandboxed frame with an opaque origin
- **WHEN** a login form is in a sandboxed frame whose origin is `null`
- **THEN** no suggestion is shown and no fill is possible

#### Scenario: Tenant subdomains on a private suffix
- **WHEN** the page is `https://bob.github.io` and the login was saved for `https://alice.github.io`
- **THEN** the login is not suggested and cannot be filled without the user first adding the address to the item

### Requirement: Scheme Downgrade Guard
A login saved for an HTTPS address SHALL NOT be offered inline or by shortcut on an HTTP page of the same host. The popup MAY fill it only after a warning that names the insecure connection. Loopback hosts are exempt.

#### Scenario: Captive portal imitates a site
- **WHEN** a network serves `http://bank.example` and a login exists for `https://bank.example`
- **THEN** no menu opens and the shortcut shows the insecure-page warning instead of filling

### Requirement: Cross-Origin Frame Gating
For a frame whose registrable domain differs from the top page, a login SHALL be offered only if it matches the frame's own origin. It MAY be filled directly only when the frame is on the reviewed SSO allowlist; otherwise the user MUST confirm in extension UI showing both sites. Cards follow the payment allowlist in the same way.

#### Scenario: Hidden login frame on an unrelated site
- **WHEN** `https://blog.example` embeds a login frame from `https://shop.example` that is not allowlisted
- **THEN** choosing the matching login opens a confirmation naming both sites, and nothing is filled unless the user confirms

#### Scenario: Item matches only the top page
- **WHEN** a cross-origin frame shows a login form and the saved login matches the top page but not the frame
- **THEN** the login is not offered in that frame

#### Scenario: Allowlisted payment frame
- **WHEN** the user chooses a card on a shop using an allowlisted payment provider's split card frames
- **THEN** number, expiry and code are each filled in their own frame from one user action, with only the value each frame needs

### Requirement: Visibility Gating
A field SHALL receive a value only if, at fill time, it is rendered, at least 8 by 8 px, inside the reachable page area, not transparent, clipped or covered, and enabled. The check MUST run again for every field in the group, not only the focused one.

#### Scenario: Hidden password harvester
- **WHEN** a page shows a username field and hides a password field with zero opacity, clipping, off-screen position or a one-pixel size
- **THEN** the username may be filled and the password field receives nothing

#### Scenario: Legitimate visually hidden password step
- **WHEN** an identifier-first page keeps its password field hidden until the next step
- **THEN** the password is not filled at the first step and is offered once the field becomes visible

### Requirement: Identifier-First Continuation
After a user fills an identifier, the extension SHALL be able to complete the password and one-time-code steps of the same sign-in from that single choice. A continuation MUST be limited to the same tab, item, verified matching origin and 120 seconds, MUST be used once per step, MUST pass every target check, and MUST NOT submit the form.

#### Scenario: Two-page sign-in
- **GIVEN** the user filled a username on step one
- **WHEN** the site navigates to a password page that matches the same item within 120 seconds
- **THEN** the password is filled when the field becomes visible, and a brief notice shows which login was used

#### Scenario: Redirect to another site
- **WHEN** the next step loads on an origin that does not match the item
- **THEN** the continuation is discarded and nothing is filled

#### Scenario: User disabled continuation
- **WHEN** the continuation setting is off
- **THEN** each step needs its own user action

### Requirement: Save and Update Prompts
The extension SHALL detect likely successful sign-in, sign-up and password-change submissions, including those without page loads, and offer to save or update. It MUST avoid prompting for unchanged credentials, failed sign-ins and never-save sites, and MUST let the user edit name, username, address and folder before saving.

#### Scenario: Password changed on a site
- **WHEN** the user completes a change-password form for a saved login
- **THEN** the extension offers to update that login, and the previous password is kept in its history

#### Scenario: Failed sign-in
- **WHEN** a submitted form reappears with an error and the password field is still shown
- **THEN** no save prompt appears

#### Scenario: Vault is locked at submission
- **WHEN** a new login is submitted while the vault is locked
- **THEN** the prompt offers to unlock and save, and saves after unlock

### Requirement: Bounded Handling of Captured Credentials
Submitted values captured for a save prompt SHALL be sent only to the background, held only in memory-backed trusted storage, and deleted on save, dismissal, lock, tab close or after 2 minutes. They MUST NOT be captured from vetoed, card, or one-time-code fields.

#### Scenario: Prompt ignored
- **WHEN** the user neither accepts nor dismisses the prompt for 2 minutes
- **THEN** the captured values are deleted and the prompt closes

### Requirement: Password Generation in Context
On new-password fields the extension SHALL offer a generated password that satisfies the site's declared rules and field limits, fill both new and confirmation fields, and record it in encrypted generator history before filling. A generated password MUST be recoverable even if the user never submits or saves.

#### Scenario: Site declares password rules
- **WHEN** the field has `passwordrules="minlength: 12; maxlength: 20; required: digit; allowed: [-_]"`
- **THEN** the generated password satisfies every rule

#### Scenario: Browser crashes after filling
- **WHEN** the browser crashes after a generated password was filled but before saving
- **THEN** the password is available in generator history after unlock, labeled with site and time

### Requirement: One-Time Codes
For a login with a TOTP secret, the extension SHALL offer the current code on one-time-code fields with its remaining time, and after a password fill SHALL copy the code to the clipboard if the user enabled it. Codes with less than 3 seconds left MUST be replaced by the next valid code.

#### Scenario: Code about to expire
- **WHEN** the user chooses a code with 2 seconds left
- **THEN** the extension waits for the next period and fills the new code

#### Scenario: Auto-copy after fill
- **GIVEN** auto-copy is enabled
- **WHEN** a login with a TOTP secret is filled
- **THEN** the current code is copied, a notice says so, and normal clipboard clearing applies

### Requirement: Cards, Identities, API Keys and Custom Fields
The engine SHALL fill payment cards, identities, API-key items and user-defined custom fields. Card security codes and items marked for re-prompt MUST require re-verification according to the item's setting. Custom fields MUST match by exact normalized name, id or label.

#### Scenario: Combined expiry format
- **WHEN** a field expects `MM / YY` or `MMYYYY` as shown by its placeholder or pattern
- **THEN** the card's expiry is formatted to match

#### Scenario: Card on an insecure page
- **WHEN** a payment form is on an HTTP page
- **THEN** cards are not offered

#### Scenario: Custom field match
- **WHEN** an item has a custom field named `tenant` and the page has an input with id `tenant`
- **THEN** that input is filled together with the login

### Requirement: Site Quirks and User Overrides
Bundled quirks SHALL be able to correct classification, fill strategy and submit targets for specific sites. Users MUST be able to disable suggestions per site and reassign a field's kind locally. Neither quirks nor overrides can bypass gesture, origin, scheme, frame or visibility checks.

#### Scenario: User corrects a field
- **WHEN** the user marks a misclassified field as username through the context menu
- **THEN** the correction applies on later visits to that site, is stored encrypted, and can be reset in options

### Requirement: Truthful Fill Results
Every fill SHALL produce a result listing the field kinds filled, skipped and failed with reason codes and no values. The UI MUST tell the user when a fill was partial and offer copy actions for what is missing.

#### Scenario: Password could not be set
- **WHEN** the username is filled but every strategy fails for the password
- **THEN** the user sees a partial-fill notice with a copy-password action
