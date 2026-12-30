# Spec Delta

## Purpose
Define how one browser profile suggests only items with chosen tags, while the whole vault stays available there.

## ADDED Requirements

### Requirement: Tags per Browser
The options page SHALL let the user choose any number of the vault's tags for this browser profile. The choice MUST be stored only on this device and encrypted with the vault key, and MUST NOT be synced. Without a choice, all items SHALL be suggested.

#### Scenario: Two browsers with one vault
- **GIVEN** a work browser with the tag `Work` chosen and a personal browser without a choice
- **WHEN** the user opens a site with one login tagged `Work` and one without tags in both
- **THEN** the work browser suggests one login and the personal browser suggests two

#### Scenario: Another account signs in
- **WHEN** another account replaces the one in this browser
- **THEN** the stored choice is deleted

### Requirement: Only Items with a Chosen Tag Are Suggested
While tags are chosen, the inline menu, toolbar badge, popup, side panel, fill shortcut and passkey windows SHALL suggest only items with at least one of them. A choice that the user makes for one item, a sign-in that has begun, and requests of the desktop app and of agents MUST NOT be affected.

#### Scenario: One login is left
- **GIVEN** two logins for a site, of which one has the chosen tag
- **WHEN** the user presses the fill shortcut
- **THEN** the login with the tag is filled without a question

#### Scenario: Only other logins fit
- **GIVEN** a site whose only login has no chosen tag
- **WHEN** the user presses the fill shortcut
- **THEN** nothing is filled and the popup opens, where the login can be shown

### Requirement: Everything Stays Reachable
Wherever items were left out, the extension SHALL offer to show all of them in one action, with their number. The list of places for a new passkey SHALL have them at its end, in a group of their own. In the inline menu, that action MUST pass the same visibility checks as a choice, and the checks MUST start again before an item that has just appeared can be chosen.

#### Scenario: Show all in the popup
- **WHEN** the user chooses "Show all" on a site with one login left out
- **THEN** that login appears in the list and can be filled

#### Scenario: Double click in the inline menu
- **WHEN** the user double-clicks "Show all"
- **THEN** the other items appear and none of them is filled

#### Scenario: Sorting items
- **WHEN** the user starts to select several items
- **THEN** the list has all items, so that those without a tag can get one

### Requirement: New Items Belong to the Browser
An item that is created in a browser with chosen tags, by a save offer, the item form or a new passkey, SHALL get the first chosen tag unless it already has a chosen one. Changing an existing item MUST NOT change its tags.

#### Scenario: Saved login is suggested again
- **WHEN** the user saves a new login in a browser with the tag `Work` chosen
- **THEN** the login has the tag `Work` and is suggested on the next visit

### Requirement: Duplicate Checks Use the Whole Vault
Whether credentials are new or changed, and whether an account already has a passkey, SHALL be decided with all items. A login with the user name of a new passkey MUST be offered as its place even without a chosen tag.

#### Scenario: Known login without the tag
- **GIVEN** a login without a chosen tag
- **WHEN** the user signs in with exactly those credentials
- **THEN** the extension does not offer to save them

### Requirement: Renamed and Deleted Tags
Renaming a chosen tag in this browser SHALL keep it chosen under its new name. When none of the chosen tags exists any more, the extension SHALL suggest all items and say so in the popup and the settings, until the user chooses other tags or dismisses it.

#### Scenario: Renamed on another device
- **GIVEN** a browser with only the tag `Work` chosen
- **WHEN** another device renames `Work` to `Job`
- **THEN** this browser suggests all items and names the tag that is gone
