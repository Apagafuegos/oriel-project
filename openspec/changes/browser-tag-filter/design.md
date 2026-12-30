# Design

## Decisions

**Left-out items are marked, not removed.** The background answers with `hidden: true` on items without a chosen tag, and the views leave them out until the user asks. "Show all" then needs no second request, and callers that need the whole vault (duplicate checks, continued sign-ins, passkey upgrades) cannot miss an item by accident. The search is paged, so there the background filters and reports how many it left out.

**Any chosen tag is enough.** Requiring all of them would make a second tag narrow the list, which is not what "work and shared" means.

**New items get the first chosen tag**, unless they have a chosen one already. Adding all of them would sort an item into places that the user did not name.

**Explicit choices are never filtered:** an item opened from the search, "Open and fill" of the desktop app, agent grants, and the next step of a sign-in that has begun.

**The setting is sealed with the vault key** in `storage.local`, like the settings for single sites, because tag names say something about the vault. It is not synced, and it is deleted when another account takes over the browser.

**Tags have no ID.** A rename in this browser is carried over. If no chosen tag exists any more, for example after a rename on another device, everything is suggested and the popup and the settings say so. An empty list would look like a lost vault.

**"Show all" in the inline menu passes the same visibility gate as a choice**, and then the gate arms again, so that a double click cannot choose an item that has just appeared. It never reaches the background.

**Selecting several items always lists the whole vault**, because that is how items get their tags.

## Not included

- Tags per website, and filters by folder.
- Keeping items off a browser altogether, which would need sync scopes on the server.
- The Android, Apple and desktop apps.
