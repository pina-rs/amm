---
amm: breaking
---

# Update to Pina 0.27 and reset the schema history

The program, Rust clients, Surfpool tests and development CLI now use Pina 0.27.0 and `pina_abi` 0.22.0. Programs that call `pina_amm_cpi` must pin `pina` to `=0.27.0`.

Pina 0.27 cannot read the ABI 0.21 history, so the AMM starts a new one. This is a reset, not a migration: a pool written by an earlier build cannot be read or migrated by this one. The old history is kept under `programs/pina_amm/migrations-archive/`.

- `Pool` accounts and `PoolSynced` events carry schema version `0` instead of `1`. Their field layouts are unchanged.
- The `PoolSyncedV0` event and its decoders are removed from the generated clients.
- The generated `Migrate` builders take a list of accounts and an optional step limit, as Pina 0.27 defines the reserved instruction.

The program still builds for speed, with `opt-level = 3`. The `pina_amm.so` binary is 67,224 bytes, down from 74,544 bytes with Pina 0.26.1. The `compact` profile was measured and rejected because it raised the compute cost of a swap.
