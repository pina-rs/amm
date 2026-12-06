---
amm: patch
---

# Update Pina to 0.26.0

Track the Pina 0.26.0 release so the program, CPI crate, clients, CLI and Surfpool tests build against the current framework. Pina 0.26 moves the runtime to Pinocchio 0.12 and `solana-address` 2.9.1, defaults `pina_test` clients to Transaction v1, and switches the entrypoint macros to the SIMD-0449 trailing account-pointer table, so the Surfpool harness now enables that feature and uses `surfpool-sdk` 1.9.0. No program source or public client signature changed; the regenerated CPI module gains the program's IDL documentation. The deployed binary shrinks from 92,872 to 75,312 bytes (-18.9%) and every measured instruction stays inside its existing compute-unit budget.
