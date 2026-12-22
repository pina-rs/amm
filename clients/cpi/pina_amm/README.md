# `pina_amm_cpi`

`no_std` CPI client for calling the [Pina AMM](https://github.com/pina-rs/amm) from another Solana program built with [Pina](https://github.com/pina-rs/pina). Generated from the program's IDL.

This version of the client uses Pina 0.27.0 and is planned for release as `pina_amm_cpi` 0.4.0. Until that is published, clone this repository next to your program's directory and depend on the local path:

```toml
[dependencies]
pina = { version = "=0.27.0", default-features = false, features = ["derive"] }
pina_amm_cpi = { path = "../amm/clients/cpi/pina_amm" }
```

The `derive` feature is for the `#[pda]` seeds type that signs the call below.

```rust
use pina_amm_cpi::{ProgramAccount, SwapExactIn, SwapExactInIx};

let amm = ProgramAccount::try_new(self.amm_program)?;
SwapExactIn {
	trader: self.authority,
	pool: self.pool,
	input_token: self.token_0,
	output_token: self.token_1,
	input_vault: self.vault_0,
	output_vault: self.vault_1,
	input_token_program: self.token_program,
	output_token_program: self.token_program,
	ix: SwapExactInIx { amount_in, minimum_amount_out },
}
.invoke_signed(&amm, &[authority_seeds.to_signer().as_signer()])?;
```

Full guide, including creating pools from a launchpad: [docs/cpi.md](https://github.com/pina-rs/amm/blob/main/docs/cpi.md).
