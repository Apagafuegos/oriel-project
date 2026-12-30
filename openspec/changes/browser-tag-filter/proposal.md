# Suggest only items with chosen tags, per browser

## Why

People keep a work browser and a personal one, or several profiles, with one vault. Both browsers offer every login of a site today, so the wrong account is one key away. Items already have tags, but nothing uses them for suggestions.

## What Changes

- Each browser profile can have a list of tags. Only items with one of them are suggested there: in the inline menu, on the toolbar badge, in the popup and side panel, by the fill shortcut, and in the passkey windows.
- Everything else stays in the vault of that browser. "Show all" brings it up wherever something is left out.
- Items that are created in that browser get the first chosen tag.
- Whether a login or passkey is new is still decided with the whole vault.
- Without chosen tags, which is the default, nothing changes.

## Impact

- Specs: new capability `browser-tag-filter`.
- Code: `oriel-extension` only. No change to `oriel-core`, the server or the item format.
- This is a convenience and not a security boundary. Everything is still synced to, and can be opened in, every browser.
