# Decisions

| Slug | Choice | Symbols |
|------|--------|---------|
| pool-public-key-is-ed25519 | Configured pool key is Ed25519; handshake seals to its Montgomery form | `parse_pool_public_key`, `perform_handshake`, `to_montgomery` |
| coinbase-payout-requires-authenticated-handshake | Cached coinbase payout is returned only after a verified pool-key handshake | `get_coinbase_payout`, `session_authenticated`, `authenticated` |
| bad-pool-key-fails-setup | A non-empty malformed `pool_public_key` fails setup; it is not treated as unset | `parse_pool_public_key`, `DatumServer::new`, `pool_public_key` |
| signature-covers-plain-header | Message signatures cover the packed header before XOR, not the wire header | `send_message`, `receive_message_internal`, `apply_header_xor` |
| handshake-seal-uses-crypto-box | Handshake hello is sealed with `crypto_box`, not libsodium | `perform_handshake`, `crypto_box`, `seal` |
| session-nonces-derived-from-header-key | Both session nonce counters start from a hash of the hello header key | `initialize_session_nonce`, `send_nonce`, `recv_nonce` |
| submit-pow-tentative-counts-as-accepted | `submit_pow` treats pool byte `0x55` as accepted, same as `0x50` | `submit_pow`, `0x55`, `0x50` |
