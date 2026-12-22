# Migration archive

Historical records only. Nothing here is read by a build, a test, or the `pina` CLI, and nothing here should be edited. The active history is [`../migrations/`](../migrations/).

## `abi-0.21/`

The migration history written by Pina 0.25 and 0.26 (`abiVersion` `0.21`), kept byte for byte.

Pina 0.27 reads only `abiVersion` `0.22` and has no converter from `0.21`. The AMM took a breaking reset rather than keep the old history: no deployed data needed to survive, and the pre-release policy in [`AGENTS.md`](../../../AGENTS.md) allows it. The active history is a new version-0 baseline created with the Pina 0.27.0 CLI.

| Path                                    | Contents                                                |
| --------------------------------------- | ------------------------------------------------------- |
| `manifest.json`                         | Every schema and version up to the reset                |
| `publications.json`                     | The devnet publication receipt recorded by the old CLI  |
| `transitions/account_1_02/v0_to_v1.rs`  | The `Pool` transition that widened the price oracle     |
| `.lock`                                 | The CLI's empty lock file                               |

### What the reset changes on chain

`Pool` accounts and `PoolSynced` events now carry schema version `0` instead of `1`. Field layouts are the same. A program built from the new baseline cannot read a pool written by the old one, and it has no migration route for it. Do not upgrade the deployment named in the receipt in place: deploy a fresh program identity, or first confirm that nothing on it needs to be kept.
