# NKA-CLOSED-2026-020: Nested dma-ranges narrowing adds two device-tree values without a check, but the sum cannot overflow

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | device tree parsing (dma-ranges narrowing) |
| Location | kernel:src/arch/fdt/node/dma_narrow.rs:52-63; kernel:src/arch/fdt/node/dma_window.rs:42-70; kernel:Cargo.toml:1641 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A device tree with nested dma-ranges entries carrying very large child addresses makes the narrowing step add two u64 values without a check, which would panic at boot because the release profile enables overflow checks.

## Why it is not a finding

The add at kernel:src/arch/fdt/node/dma_narrow.rs:60 cannot overflow because every window the code produces keeps bus_base + size within u64::MAX. The walk starts from bus_base 0 and size u64::MAX (kernel:src/arch/fdt/node/dma_window.rs:60). A new window is made only when hi > lo (dma_narrow.rs:57), lo is at least cpu_base, and hi - cpu_base is at most the old size, so the sum at :60 stays strictly below bus_base + size, and the invariant carries to the next ancestor bus.

## Routes tried

1. Checked the invariant bus_base + size at most u64::MAX across narrowings: it holds, which stops the claim.
2. Checked the scenario of child addresses near 2^63 at two buses: the second lo is capped by the first window.
3. Checked underflow in the two subtractions: excluded by lo being a maximum.
4. Ran a host transcription of the arithmetic compiled with overflow checks on, on 3,000,000 random chains of up to four buses: 2,597,161 successful narrowings and no panic. The kernel itself was not built or booted.

## Evidence

Checked independently of the original write-up: yes.

- Host arithmetic check of a transcription of the narrowing step, not a kernel run.
