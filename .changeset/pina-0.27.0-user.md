---
amm: user
---

# Create new pools with a smaller AMM build

## User impact

Pools and clients from earlier releases do not work with this one. The saved data format starts over, so this version cannot read or move a pool made by an earlier one. Use a client from this release and create new pools. The program file is also smaller: 67,224 bytes, down from 74,544, so hosting it needs less rent.

If you call the AMM from your own Rust program, pin `pina` to `=0.27.0`. This replaces the earlier advice to pin `=0.26.1`.
