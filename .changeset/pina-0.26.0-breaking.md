---
amm: breaking
---

# Require Pina 0.26 in the CPI and client crates

amm 0.2.2 moved the published `pina_amm_cpi` and `pina_amm_client` crates onto Pina 0.26, and the workspace pins `pina` to `=0.26.0`. The `pina_amm_cpi` instruction builders take `pina` account views in their public signatures, so a caller still on Pina 0.25 resolves two incompatible `pina` versions and fails to compile. That is a breaking change, released as a breaking version from here on. The on-chain instruction and account layouts are unchanged, and `pina_amm_client` exposes no Pina types in its public API.
