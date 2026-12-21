# Spec Delta

## Purpose
Define the in-page suggestion menu and notification surfaces, how they are positioned and operated, and the layered defenses that stop a hostile page from tricking a user into releasing vault data.

## ADDED Requirements

### Requirement: Extension-Origin Menu Isolation
The menu and save bar SHALL render vault data only inside an extension-origin frame hosted in a closed shadow root with a randomized element name. Item names, usernames and icons MUST NOT exist in the page's DOM, and the page MUST NOT be able to read, script or style the frame's content.

#### Scenario: Page inspects the overlay
- **WHEN** a hostile page enumerates its DOM, overrides `attachShadow` and reads every frame it can reach
- **THEN** it obtains no item name, username, item count or secret

### Requirement: Single-Use Menu Session
A menu frame SHALL receive data only after presenting a single-use token issued by the background for that exact tab, frame, document and field. Tokens MUST expire after 5 seconds if unclaimed and end when the menu closes.

#### Scenario: Page embeds the menu document itself
- **WHEN** a hostile page loads the extension's menu page in its own frame
- **THEN** the frame has no valid token, shows an empty document and cannot trigger any fill

#### Scenario: Token replay
- **WHEN** a claimed token is presented a second time
- **THEN** the background refuses it and invalidates that menu session

### Requirement: Top-Layer Placement and Positioning
The menu SHALL appear in the browser top layer next to the focused field, follow scrolling, zoom and resizing, flip when space is short, and work inside open modal dialogs and fullscreen elements. Position updates MUST NOT force layout more than once per animation frame.

#### Scenario: Field inside a modal dialog
- **WHEN** the login field is inside a dialog opened with `showModal()`
- **THEN** the menu is visible above the dialog and responds to pointer and keyboard input

#### Scenario: Field scrolls out of view
- **WHEN** the focused field leaves the visible area of its scroll container
- **THEN** the menu closes within one animation frame of detection

### Requirement: Opening Conditions
The menu SHALL open only for a classified field that passes visibility checks, after a trusted focus, pointer or key action by the user. Focus caused by page script or `autofocus` without prior user activation MUST NOT open it. No secret value may be sent to the menu or page when it opens.

#### Scenario: Autofocused login page
- **WHEN** a page loads with an autofocused username field and the user has not interacted
- **THEN** no menu opens until the user clicks the field, presses Arrow Down or uses the shortcut

#### Scenario: Synthetic focus events
- **WHEN** a page dispatches untrusted focus and click events on a login field
- **THEN** no menu opens

### Requirement: Keyboard Operation Without Stealing Focus
While the menu is open, focus SHALL remain in the page field. Arrow keys MUST move the active option, Enter MUST choose it only when an option is active, Escape MUST close the menu, and Tab MUST close it and move on normally. Only trusted key events count, and handled keys MUST NOT reach the page.

#### Scenario: User keeps typing
- **WHEN** the user types characters while the menu is open
- **THEN** the characters enter the field, suggestions filter by the typed text, and no option is active until an arrow key is pressed

#### Scenario: Enter with no active option
- **WHEN** no option is active and the user presses Enter
- **THEN** the key passes to the page and nothing is filled

#### Scenario: Page forges key events
- **WHEN** the page dispatches untrusted Arrow Down and Enter events
- **THEN** the menu ignores them and nothing is filled

### Requirement: Assistive Technology Access
The menu SHALL expose listbox and option semantics, announce availability and the active option through the extension frame, and offer an accessible mode in which a second Arrow Down moves focus into the menu and Escape returns it to the field. It MUST conform to WCAG 2.2 AA, including forced colors and 200 percent zoom.

#### Scenario: Accessible mode
- **GIVEN** accessible menu mode is enabled
- **WHEN** the user presses Arrow Down twice in a username field
- **THEN** focus moves to the first option, a screen reader announces its name and position, and Escape returns focus to the username field

### Requirement: Arming Delay
A menu SHALL ignore activation until it has been continuously visible and unmoved, relative to its anchor field, for at least 300 ms. Reopening, repositioning by more than 8 px relative to the field, or any detected tampering MUST restart the delay.

#### Scenario: Double-click trap
- **WHEN** a page opens the menu under the pointer between the two clicks of a double-click
- **THEN** the second click does not fill anything

### Requirement: Complete Trusted Activation
Pointer activation SHALL require a trusted pointer-down followed by a trusted pointer-up on the same option, both after arming and without an intervening visibility loss. Hover, untrusted events and pointer-up alone MUST NOT activate an option.

#### Scenario: Drag release over the menu
- **WHEN** the user presses the pointer on the page, drags and releases over an option
- **THEN** nothing is filled

### Requirement: Occlusion and Transparency Detection
Before every activation the menu SHALL prove it is visible. Browsers with visibility tracking MUST use it from inside the extension frame. Other browsers MUST combine hit-testing at several points, computed-style checks of host and ancestors, and frame-reported geometry. Any failed check MUST block activation.

#### Scenario: Transparent overlay attack
- **WHEN** the page makes the menu or an ancestor transparent, clipped, scaled or filtered, or covers it with another top-layer element that ignores pointer events
- **THEN** activation is blocked and nothing is filled in Chromium, Firefox and Safari builds

#### Scenario: Browser lacks visibility tracking
- **WHEN** the fallback checks cannot establish visibility with certainty
- **THEN** the menu does not fill and offers completion through the toolbar popup, which the page cannot cover or restyle

### Requirement: Tamper Lockout
The extension SHALL watch the menu host, `html` and `body` for attribute and child changes that can affect menu rendering. A relevant change MUST restore the host's protected styles and block activation for 500 ms. Three such events in 10 seconds MUST close the menu for that document and direct the user to the toolbar popup.

#### Scenario: Style flicker attack
- **WHEN** a page toggles `body` opacity between 0 and 1 every 50 ms
- **THEN** activation never succeeds and the menu closes after the third event

#### Scenario: Benign class change
- **WHEN** a page toggles a `body` class that does not change the computed visibility, transform, filter or stacking of the menu
- **THEN** the menu stays usable

### Requirement: Minimal Disclosure in the Menu
The menu SHALL show item names and usernames only for items matching the frame's verified origin, and MUST NOT show passwords, full card numbers, security codes or TOTP seeds. Items that match only by registrable domain MUST display the saved host.

#### Scenario: Subdomain match
- **WHEN** a login saved for `login.example.com` is suggested on `shop.example.com`
- **THEN** the option shows the saved host so the user can see the difference

#### Scenario: Card suggestion
- **WHEN** a card is suggested in a payment form
- **THEN** the option shows brand, last four digits and expiry only
