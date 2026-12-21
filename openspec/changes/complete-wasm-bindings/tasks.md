# Tasks

All tasks are `[MASTER-ONLY]`, because they are the boundary between vault keys and JavaScript. All paths are in the `pk-core` repository unless they say otherwise.

- [x] 1.1 Add `UserHybridKeypair` (generate, seal, open) to `pk-crypto` and seed encoding for `BridgeIdentity` to `pk-ipc-proto`. Verify: `cargo test -p pk-crypto -p pk-ipc-proto`.
- [x] 1.2 Bind OPAQUE registration and login, account wrap and unlock record in `pk-wasm`. Verify: `cargo test -p pk-wasm`, with a complete exchange against the server side of `pk-crypto`.
- [x] 1.3 Bind bulk summaries, whole records and arbitrary fields. Verify: `cargo test -p pk-wasm`, including one damaged item among good ones.
- [x] 1.4 Bind passkey creation, listing and assertion on encrypted items. Verify: `cargo test -p pk-wasm && npm --prefix bindings/wasm test`, with signatures checked by an independent verifier.
- [x] 1.5 Bind the bridge handshake, identity custody and message encoding. Verify: `cargo test -p pk-wasm`, against the responder of `pk-ipc-proto`.
- [x] 1.6 Build, test and size-check the npm package `@pk/core-wasm` in `bindings/wasm`. Verify: `npm --prefix bindings/wasm run build && npm --prefix bindings/wasm test && npm --prefix bindings/wasm run size`, and the same in CI.
- [ ] 1.7 Release `pk-core` v0.1.1 with the package and `SHA256SUMS`. Verify: the checksum of the downloaded file.
- [ ] 1.8 Update `docs/contracts.md` in `pk-extension` with the final names and types. Verify: the table names the release.
