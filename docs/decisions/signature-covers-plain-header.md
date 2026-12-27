# signature-covers-plain-header

Status: current
Symbols: `send_message`; `receive_message_internal`; `apply_header_xor`

## Choice

An outbound DATUM message is signed over the packed header
before XOR obfuscation, concatenated with the payload bytes
that go on the wire. Inbound verification uses the
deobfuscated header, not the four XOR bytes read from the
socket.

## Because

`send_message` serializes the header, then XORs a copy for the
wire. The Ed25519 signature is over `header_bytes` plus
`encrypted_data`. The socket write is `[header_xor][signature]
[encrypted_data]`. `receive_message_internal` reads the XOR
header, runs `apply_header_xor` to recover the packed header,
then verifies the signature over that recovered header plus
the payload. Signing the obfuscated header would make the
signature depend on the current XOR key, which both sides
update after every header.

## Rejected

Signing the four bytes that are actually written, or verifying
against the raw socket header. That binds the signature to the
obfuscation key and breaks as soon as send and receive disagree
about whether the signed bytes are pre- or post-XOR. Signing
only the payload would leave the command and length unsigned.
Dropping signatures because the channel is already encrypted
is not what `is_signed: true` does on send.

## Falsify

A send path that signs `header_xor`, or a receive path that
verifies against the bytes read before deobfuscation. Untested
here: a live pool message whose signature covers the plain
header.

## Anchors

`send_message` signature block in `src/datum_protocol.rs`.
`receive_message_internal` verify block in the same file.
`apply_header_xor` produces the wire header and the recovered
header.
Handshake send writes an XOR header and does not use this
post-handshake signature path for the sealed hello body.
