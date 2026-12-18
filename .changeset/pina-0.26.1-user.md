---
amm: user
---

# Update Rust pins and TypeScript imports

## User impact

If your Rust project pins Pina to `=0.26.0`, update that pin to `=0.26.1` when upgrading the AMM crates. Projects that already use `0.26` can keep their existing version range.

If you imported helpers such as `getPinaPodBoundedStringDecoder` directly from `pinaPodCodecs.ts`, switch to `getPoolDecoder()` for pool accounts. The account bytes and instruction formats are unchanged.
