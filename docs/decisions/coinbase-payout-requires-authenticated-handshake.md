# coinbase-payout-requires-authenticated-handshake

Status: current
Symbols: `get_coinbase_payout`; `session_authenticated`; `authenticated`

## Choice

`DatumPool::get_coinbase_payout` returns the cached payout only
when the protocol client reports `session_authenticated`. A
connected session without a verified pool-key handshake yields
`None`.

## Because

`authenticated` is set only after `verify_handshake_reply`
succeeds against the configured pool key. With no pool key the
handshake still completes, a warning is logged, and
`authenticated` stays false. `fetch_coinbase_payout` can still
fill `current_coinbase` on that session. The getter is the gate
that keeps those outputs off the inter-module API and off
`DatumServer::get_coinbase_payout`. `pool_info.has_coinbase`
still reports whether the cache is filled; that CLI flag is not
this gate.

## Rejected

Returning `current_coinbase` whenever `protocol_client` is
`Some`. That would hand payout scripts to Stratum after an
unauthenticated or keyless handshake. Clearing the cache on a
keyless connect is not what `set_template` does; the getter is
the check. Using `pool_info.has_coinbase` as the API condition
would ignore authentication.

## Falsify

A `get_coinbase_payout` path that returns outputs while
`session_authenticated` is false, or a handshake that sets
`authenticated` without verifying the configured pool key.
Untested here: an end-to-end pool session that fetches a payout
and then reads the module API.

## Anchors

`DatumPool::get_coinbase_payout` in `src/pool.rs`.
`session_authenticated` and the `authenticated` store in
`src/datum_protocol.rs` `perform_handshake`.
`DatumModuleApi` `get_coinbase_payout` in `src/api.rs`.
`DatumServer::get_coinbase_payout` in `src/server.rs`.
