# handshake-seal-uses-crypto-box

Status: current
Symbols: `perform_handshake`; `crypto_box`; `seal`

## Choice

When a pool key is configured, the handshake hello is sealed
with the `crypto_box` crate (`PublicKey::seal`). The crate
does not link libsodium or `sodiumoxide` for that step.

## Because

`Cargo.toml` depends on `crypto_box` with the `seal` feature.
`perform_handshake` builds a `crypto_box` public key from the
Montgomery form of the configured Ed25519 key and calls
`seal`. Session traffic after handshake uses
`ChaCha20Poly1305` from `chacha20poly1305`, not a sealed box.
The crate README Dependencies list still says `libsodium`.
`Cargo.lock` records `crypto_box` and does not record
`sodiumoxide` or `libsodium`. The handshake comment names a
blake2b linker conflict with `sparse-merkle-tree`. This
package's `Cargo.toml` does not list that crate; `Cargo.lock`
still includes it as a transitive dependency, and that crate
depends on `blake2b-rs`. This record does not re-link to
prove the conflict.

## Rejected

Replacing `crypto_box` with libsodium or `sodiumoxide` so the
README dependency line matches. That changes the native link
and the seal API. Implementing sealed boxes by hand on
`x25519-dalek` would duplicate `crypto_box`. Using the session
ChaCha cipher for the hello would skip the pool public-key
seal the handshake header flags with `is_encrypted_pubkey`.

## Falsify

A handshake that seals with libsodium, or a `Cargo.toml` that
drops `crypto_box` while still sealing the hello. Untested
here: whether a libsodium seal of the same hello interoperates
with a DATUM pool.

## Anchors

`perform_handshake` seal block in `src/datum_protocol.rs`.
`crypto_box` dependency in `Cargo.toml`.
README Dependencies `libsodium` line, which this record does
not treat as the live crate.
Session ciphers are `send_cipher` and `recv_cipher` in
`src/datum_protocol.rs`.
