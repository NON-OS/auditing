# NKA-CLOSED-2026-157: A second, unused ELF relocation engine performs raw writes, an unbounded symbol table read and a kernel-mode call

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ELF relocation engine (elf/reloc) |
| Location | kernel:src/elf/reloc/apply/write.rs:20-86, kernel:src/elf/reloc/apply/bounds.rs:21-47, kernel:src/elf/reloc/context/resolve.rs:27-34 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The elf/reloc module applies relocation entries through raw pointers with no alignment or mapping check, reads a symbol entry at an index with no table bound, and calls an address from the image for IRELATIVE entries.

## Why it is not a finding

The observation is true at the commit: stores are raw (kernel:src/elf/reloc/apply/write.rs:20-26), write_irelative transmutes and calls an address (kernel:src/elf/reloc/apply/write.rs:80-85), the only gate is containment in a segment (kernel:src/elf/reloc/apply/bounds.rs:21-47), and the symbol read has no table-size bound (kernel:src/elf/reloc/context/resolve.rs:29-33). It has no security effect at this commit because nothing calls process_relocations or RelocationContext outside the module (only the re-export at kernel:src/elf/mod.rs:68). The live spawn path uses the loader relocation code instead, and the bootloader has its own separate crate. It is worth deleting the dormant engine or hardening it before a caller is added.

## Routes tried

1. Confirmed the raw stores, the unbounded read and the call by reading the files.
2. Searched the kernel crate for callers outside src/elf/reloc: only a re-export and an unrelated type.
3. Searched other trees: the bootloader has a separate relocation implementation that does not use this one.
4. Traced the live spawn path and confirmed it does not use this engine, and that no feature gate wires it in.
5. Checked for a duplicate: the live path alignment issue is a different, published finding.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
