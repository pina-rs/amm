---
amm: breaking
---

# Update Pina to 0.26.1 and remove unused TypeScript codecs

Pin the program, Rust clients, Surfpool tests and development CLI to Pina 0.26.1. The updated macros use `pina_abi` 0.21.2 without pulling the JSON schema generator into the program build.

The generated TypeScript client no longer exports unused helpers such as `getPinaPodBoundedStringEncoder` and `getPinaPodBoundedStringDecoder` from `pinaPodCodecs.ts`. Use `getPoolDecoder()` to decode pool accounts. For standalone strings, use a codec that preserves the original UTF-8 byte limit and rejects strings that do not round-trip through UTF-8, including strings with lone surrogates. Account layouts and instruction formats are unchanged.
