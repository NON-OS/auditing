# NKA-CLOSED-2026-156: Unused dynamic linker modules read, write and call through addresses taken from ELF data

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ELF dynamic linking support (relocation, hash, init) |
| Location | kernel:src/elf/got/relocations/loops.rs:36-47, kernel:src/elf/got/relocations/write.rs:19-25, kernel:src/elf/hash/gnu/lookup.rs:39-50, kernel:src/elf/init/arrays/invoke.rs:26-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The unused got, hash and init modules would write to, read from and call addresses derived from ELF data with no segment or mapping checks if they were wired to a capsule image.

## Why it is not a finding

The observation is true at the commit: the relocation target is only checked_add of base and r_offset (kernel:src/elf/got/relocations/loops.rs:42-46) and is written through raw pointers (kernel:src/elf/got/relocations/write.rs:19-25), the hash chain walk ends only on a terminator bit (kernel:src/elf/hash/gnu/lookup.rs:39-50), and init entries are called after a non-zero check (kernel:src/elf/init/arrays/invoke.rs:26-38). It has no security effect at this commit because the only caller of any of them is inside LibraryManager, which is never instantiated outside its own module, and its input field is always None (kernel:src/elf/loader/core/loader/build_image.rs:29). The live loader uses a different relocation path (kernel:src/elf/loader/core/loader/load_entry_into.rs:20-44). It is worth removing the dormant modules or bounding every address before use.

## Routes tried

1. Confirmed the unchecked write, read and call by reading each file.
2. Searched for callers of the hash, relocation and init types outside their modules: only LibraryManager, itself unused.
3. Checked whether the input could ever be set: the only image builder sets it to None.
4. Checked for a duplicate: the published ELF findings concern the live loader path, which is different code.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
