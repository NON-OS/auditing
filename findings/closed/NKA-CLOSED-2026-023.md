# NKA-CLOSED-2026-023: The Multiboot2 tag walk loops on a zero-size tag, but the parser has no caller

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 Multiboot2 info parser (unused code) |
| Location | kernel:src/arch/x86_64/multiboot/state/parse/core.rs:76-80; kernel:src/arch/x86_64/multiboot/state/parse/core.rs:171-172; kernel:src/arch/x86_64/multiboot/ops/init.rs:33-42; kernel:scripts/baselines/unreachable.txt:1253 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The Multiboot2 tag walk never advances on a tag of size 0 and overflows on a size near 2^32, so a crafted info block could hang or crash early boot.

## Why it is not a finding

The reading of the loop is accurate (kernel:src/arch/x86_64/multiboot/state/parse/core.rs:171-172 advances by a size that can be 0), but the parser is reachable only through init_with_info (kernel:src/arch/x86_64/multiboot/ops/init.rs:33-42), which nothing calls. The project dead-code baseline lists it (kernel:scripts/baselines/unreachable.txt:1253). The x86_64 entry code calls kernel_entry with the UEFI loader handoff, not a Multiboot2 info pointer (kernel:src/arch/x86_64/asm/start.S:42-45).

## Routes tried

1. Searched for a caller of init_with_info, initialize and parse_info: none.
2. Checked the entry assembly for a Multiboot2 pointer: none is passed.
3. Checked the other init_early function: it does not touch Multiboot2.
4. Not run: nothing was built or booted.

## Evidence

Checked independently of the original write-up: yes.

- Read the code and searched callers at the audited commit; nothing was built or run.
