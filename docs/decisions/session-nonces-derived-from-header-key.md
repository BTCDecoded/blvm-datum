# session-nonces-derived-from-header-key

Status: current
Symbols: `initialize_session_nonce`; `send_nonce`; `recv_nonce`

## Choice

After handshake, both `send_nonce` and `recv_nonce` start at
the same `u64` derived from the hello header XOR key, the
string `datum_nonce_init`, and `DATUM_PROTOCOL_VERSION`. They
do not start at zero and they are not drawn independently.

## Because

`perform_handshake` stores the random hello `header_key`, then
sets both nonce mutexes to `initialize_session_nonce(header_key)`.
That function SHA-256s `datum_nonce_init`, the key as
little-endian bytes, and the version string, and takes the
first eight hash bytes as a little-endian counter.
`send_message` and `receive_message_internal` then use that
counter in a 12-byte ChaCha nonce and increment it. A pool
that derives the same start value stays in lockstep; a client
that starts at zero or at a fresh random counter decrypts with
the wrong nonce.

## Rejected

Starting both counters at 0. That is the value in
`DatumProtocolClient::new`, and handshake overwrites it.
Drawing a random nonce per direction would desynchronize from
a pool that hashes the header key. Using the header key
itself as the counter skips the hash and the version string
the live function includes.

## Falsify

A handshake that leaves `send_nonce` or `recv_nonce` at 0, or
that sets the two directions to different starts. Untested
here: a live pool session that decrypts the first
post-handshake message with this derived counter.

## Anchors

`initialize_session_nonce_static` in `src/datum_protocol.rs`.
`perform_handshake` nonce store in the same file.
`create_nonce` builds the 12-byte ChaCha nonce from the
counter.
`test_session_nonce_initialization` checks determinism for one
header key.
