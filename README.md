# rattle-xchacha

CFRG `HChaCha20` & 192-bit extended-nonce `XChaCha20-Poly1305` authenticated encryption (CFRG vector verified) — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_xchacha`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_xchacha_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
