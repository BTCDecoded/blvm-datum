# bad-pool-key-fails-setup

Status: current
Symbols: `parse_pool_public_key`; `DatumServer::new`; `pool_public_key`

## Choice

A non-empty `pool_public_key` that is not hex, not 32 bytes, or
not an Ed25519 public key fails `DatumServer::new`. Setup does
not treat that value as “no key” and does not continue with an
unencrypted handshake.

## Because

`DatumServer::new` reads `pool_public_key` from the module
config map. Empty or missing stays `None`, and connect then
uses `DatumProtocolClient::new` with an unencrypted hello.
A present non-empty value goes through `parse_pool_public_key`
and the `?` aborts server creation on error. That keeps a typo
from silently dropping encryption and from looking like the
operator chose the unencrypted path. The README sample that
leaves the key unset is the unencrypted case; a bad set value
is a different branch.

## Rejected

Mapping a parse error to `None` and warning, the same way a
missing key is handled. That would start the module with an
unencrypted channel after the operator tried to set a key.
Skipping only the hex check and still connecting would seal to
garbage or fail later in handshake with a less specific error.
Requiring the key always would break the documented unset path.

## Falsify

A setup path that logs a bad `pool_public_key` and still calls
`connect` with no key. Untested here: node spawn with a
malformed key in `[modules.blvm-datum]`. The unit tests
`malformed_pool_key_is_rejected` cover the parser only.

## Anchors

`parse_pool_public_key` in `src/datum_protocol.rs`.
`DatumServer::new` pool key match in `src/server.rs`.
`DatumProtocolClient::new` versus `new_with_pool_key` in
`src/pool.rs` `connect`.
The `malformed_pool_key_is_rejected` test in
`src/datum_protocol.rs`.
