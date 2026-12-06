---
amm: minor
---

# Update Pina to 0.26.0

Track the Pina 0.26.0 release so the program, CPI crate, clients, CLI and Surfpool tests build against the current framework. Pina 0.26 moves the runtime to Pinocchio 0.12 and `solana-address` 2.9.1, defaults `pina_test` clients to Transaction v1, and switches the entrypoint macros to the SIMD-0449 trailing account-pointer table, so the Surfpool harness now enables that feature and uses `surfpool-sdk` 1.9.0. No instruction, account, or builder signature changed; the regenerated TypeScript pod codec module adds bounded-bytes helpers, which monochange classifies as a minor API addition. The deployed binary shrinks from 85,552 to 75,312 bytes (-11.97%, measured by the CI benchmark against the previous main) and every measured instruction uses fewer compute units.
