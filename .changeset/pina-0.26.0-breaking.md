---
amm: major
---

# Pina 0.26 is required by the CPI and client crates (breaking)

amm 0.2.2 moved the published `pina_amm_cpi` and `pina_amm_client` crates onto Pina 0.26. Their public instruction builders take `pina` account views, so callers still on Pina 0.25 now resolve two incompatible `pina` versions and fail to compile. That is a breaking change, released as a breaking version from here on. The on-chain instruction and account layouts are unchanged. Callers must use `pina = "0.26"` with this release.
