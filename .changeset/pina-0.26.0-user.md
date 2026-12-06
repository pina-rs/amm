---
amm: user
---

# Update your Pina dependency before upgrading

## User impact

If you call the AMM from your own Solana program with the `pina_amm_cpi` crate, switch your `pina` dependency to `=0.26.0` before you upgrade to this release. Programs that still use Pina 0.25 will stop compiling with the new crate. The AMM's on-chain behavior, accounts and instructions are unchanged, so nothing needs to change on the network.
