# NKA-CLOSED-2026-154: ELF finalisation code calls addresses taken from the ELF in kernel mode after only a non-zero check

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ELF dynamic linking support (finalisation) |
| Location | kernel:src/elf/libmgr/manager/lifecycle/finalize.rs:23-42, kernel:src/elf/fini/arrays/validate.rs:21-37, kernel:src/elf/fini/arrays/invoke.rs:26-40 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

If LibraryManager::finalize ran on a loaded image, it would read function pointers from the ELF finalisation array and call them, and the finalisation entry, in kernel mode, with only a non-zero check on the addresses.

## Why it is not a finding

The observation is true at the commit: the validation checks only a non-zero address, entry alignment and no overflow (kernel:src/elf/fini/arrays/validate.rs:21-37), and invoke_addr and invoke_array transmute ELF-supplied values and call them (kernel:src/elf/fini/arrays/invoke.rs:26-40). It has no security effect at this commit for two reasons. Nothing instantiates or calls LibraryManager outside src/elf/libmgr (the only reference is the re-export at kernel:src/elf/mod.rs:64). And the only image builder sets dynlink_info to None (kernel:src/elf/loader/core/loader/build_image.rs:29), so even a future caller would find nothing to call. It is a contract defect in dormant code; deleting it, or bounding the addresses to the loaded image before any caller is added, is worth doing.

## Routes tried

1. Confirmed the unchecked read and call by reading the validate and invoke files.
2. Searched for any instantiation or call of LibraryManager, FiniArrayRunner and the invoke functions outside their modules: none.
3. Searched for any writer of dynlink_info: only the builder that sets None.
4. Checked for a duplicate: the published ELF findings concern the live loader, which is different code.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
