# NKA-CLOSED-2026-024: The Multiboot2 ELF-sections tag parser has unbounded sizes, but the parser has no caller

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 Multiboot2 info parser (unused code) |
| Location | kernel:src/arch/x86_64/multiboot/state/parse/elf.rs:42-52; kernel:src/arch/x86_64/multiboot/state/parse/elf.rs:68-69; kernel:src/arch/x86_64/multiboot/state/parse/core.rs:121; kernel:src/arch/x86_64/multiboot/ops/init.rs:33-42 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The ELF-sections tag parser reserves a vector from an unbounded count, multiplies in u32, and reads 64 bytes at an offset not bounded by the tag size, so a crafted tag could abort boot or read outside the tag.

## Why it is not a finding

The reading is accurate (kernel:src/arch/x86_64/multiboot/state/parse/elf.rs:42-52 checks only a minimum size), but the only caller is the tag walk, reachable only through init_with_info, which nothing calls (kernel:src/arch/x86_64/multiboot/ops/init.rs:33-42; kernel:scripts/baselines/unreachable.txt:1253). The stored elf_sections field has no reader outside the parser.

## Routes tried

1. Searched for another caller of the ELF-sections parser: none.
2. Searched for a reader of the stored sections that could expose the bytes read: none outside the module.
3. Not run: nothing was built or booted. This is a separate defect from the tag-walk case but has the same reachability.

## Evidence

Checked independently of the original write-up: yes.

- Read the code and searched callers at the audited commit; nothing was built or run.
