# Design

## Handles

Sessions, pending logins and bridge objects live in WASM memory behind `u32` handles. Handles are never reused. Pending states are used once: a second use fails, also after an error.

## Login and registration

| Step | Function | Result |
| --- | --- | --- |
| Start | `opaque_login_start(account_id, password, kdf_params)` | state, message 1 |
| Finish | `opaque_login_finish(state, message 2)` | state, message 3 |
| Confirm | `opaque_login_confirm(state, message 4)` | login handle |
| Open | `unlock_with_account_wrap(login, account_wrap)` | session handle |

The steps are separate because the server sends the account wrap only after the second factor. The password is given once and kept in a wiped buffer until the finish. The export key never leaves WASM. `opaque_cancel` drops any of these states.

`opaque_register_finish` also creates the vault key and the account's hybrid key pair, and returns the account wrap, the public keys and the wrapped key pair together, so that no secret crosses to JavaScript in between.

## Passkeys

`webauthn_create` takes the encrypted login (or a new one as JSON), adds the passkey and returns the new envelope together with the response. The caller stores the envelope first and answers the page afterwards. `webauthn_get` takes the envelope and the credential ID. The private key is therefore only ever in WASM memory.

Reading a whole item for the editor would break that, so `decrypt_item` empties the keys. `update_item` takes the previous envelope and puts them back.

Binary members of requests and responses are unpadded base64url, as in the `toJSON` form of WebAuthn.

## Bridge identity

The extension needs its identity before the vault is unlocked, so it cannot be encrypted with a vault key. `bridge_identity_export` returns it for wrapping with a non-extractable WebCrypto key, the same custody as the session blob.

## Package size

The code that the `psl` crate generates took the file to 1,037 KB with gzip, over the budget of 900 KB. `oriel-domain` now searches the same rules as sorted text (819 KB in total). Tests compare both for every rule. They differ for 25 names, where the crate overlooks a wildcard.

## Asynchronous functions

Expensive functions return promises, as the specification asks. WASM has one thread, so each call still blocks the background while it runs. Callers split bulk work into chunks.
