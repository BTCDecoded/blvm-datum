# pool-public-key-is-ed25519

Status: current
Symbols: `parse_pool_public_key`; `perform_handshake`; `to_montgomery`

## Choice

A configured `pool_public_key` is parsed as a 32-byte Ed25519
verifying key. Handshake sealing converts that key to Montgomery
form and then calls `crypto_box` `seal`. The 32 bytes are not
fed to `CryptoBoxPublicKey` as a raw X25519 key.

## Because

`parse_pool_public_key` hex-decodes the config value, requires
length 32, and rejects bytes that `VerifyingKey::from_bytes`
does not accept. `perform_handshake` repeats that parse, calls
`to_montgomery`, and seals the hello to the resulting X25519
bytes. `verify_handshake_reply` checks the pool reply signature
with the same Ed25519 key. Treating the config bytes as X25519
would skip the Edwards check and would disagree with the
signature key used on the reply.

## Rejected

Passing the 32 config bytes straight to `CryptoBoxPublicKey`.
That matches comments that call the field an X25519 key, and it
would accept keys that are not Ed25519 points. Sealing with
X25519 while verifying the reply as Ed25519 would split the
configured identity in two. Leaving the conversion to the
operator (store Montgomery bytes) is not what the parser does.

## Falsify

A live handshake that seals to the config bytes with no
`to_montgomery` step, or a parser that accepts a 32-byte value
`VerifyingKey::from_bytes` rejects. Untested here: interop with
a pool that publishes only an X25519 key.

## Anchors

`parse_pool_public_key` in `src/datum_protocol.rs`.
`perform_handshake` Ed25519 parse and `to_montgomery` in the
same file.
`verify_handshake_reply` uses `VerifyingKey::from_bytes` on the
configured key.
`DatumServer::new` calls `parse_pool_public_key` in
`src/server.rs`.
