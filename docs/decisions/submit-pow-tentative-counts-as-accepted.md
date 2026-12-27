# submit-pow-tentative-counts-as-accepted

Status: current
Symbols: `submit_pow`; `0x55`; `0x50`

## Choice

`DatumProtocolClient::submit_pow` returns `Ok(true)` when the
pool response byte is `0x50` or `0x55`. `0x66` returns
`Ok(false)`. Any other first byte is a protocol error.

## Because

The function sends `SubmitPow`, waits for a `SubmitPow`
response, and matches `data[0]`. The arm comments name `0x50`
as accepted and `0x55` as accepted tentatively; both set
`accepted` to true. The CLI `submit_pow` command and the
module API `submit_pow` method only see that boolean, so a
tentative accept is reported as accepted. Mapping `0x55` to
false would hide a pool reply the live match treats as
success. Unknown codes fail instead of counting as reject.

## Rejected

Accepting only `0x50`. That matches the parse comment
`(0x50 = accepted, 0x66 = rejected)` and drops the `0x55`
arm the function still implements. Returning a third CLI
state for tentative accept is not what `submit_pow` returns:
the type is `Result<bool, DatumError>`. Treating every
non-`0x66` byte as accepted would swallow unknown codes that
the `_` arm currently errors.

## Falsify

A `submit_pow` match that returns `Ok(false)` or `Err` for
`0x55`, or a CLI/API that surfaces tentative separately from
accepted. Untested here: a live pool reply of `0x55`.

## Anchors

`DatumProtocolClient::submit_pow` in `src/datum_protocol.rs`.
`DatumPool::submit_pow` in `src/pool.rs`.
`DatumServer::submit_pow` in `src/server.rs`.
CLI `submit_pow` in `src/module.rs` and API `submit_pow` in
`src/api.rs` both print or return the boolean only.
