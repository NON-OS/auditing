# NKA-CLOSED-2026-107: The loader's relocation applier writes to an address chosen by the kernel image with no bound to the loaded image

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader ELF relocation |
| Location | kernel:nonos-bootloader/src/loader/reloc/process.rs:22-111; kernel:nonos-bootloader/src/loader/reloc/types.rs:97-126 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The relocation code takes the table address, size and each target offset from the ELF file and writes through base plus offset, with no check that the table or the target lies inside the payload or the loaded image.

## Why it is not a finding

The missing bounds are true at the commit (kernel:nonos-bootloader/src/loader/reloc/process.rs:68 uses a wrapping add on the file-chosen offset, and types.rs:107-121 adds the file-chosen table address unchecked). It has no security effect because only an image that has passed the verification and attestation gate reaches the code (kernel:nonos-bootloader/src/entry/pipeline.rs:38-41; kernel:nonos-bootloader/src/boot/attestation/kernel_gate.rs:53-59), and the release kernel is built static and not relocatable (kernel:x86_64-nonos.json:31-34), so it never relocates. The signer of a relocatable image already controls all kernel code, so no capability is gained. It is defence in depth worth fixing: bound the tables and targets to the loaded image.

## Routes tried

1. Looked for a range check of the relocation table, jump table or target against the payload or image: none.
2. Traced verify-before-relocate order: relocation runs only after attestation.
3. Checked which validator gates the shipped kernel: the live one accepts relocatable images, the one that refuses them has no caller.
4. Checked the aarch64 route: it uses the fixed-address loader and never calls the relocation code.
5. Checked the published findings for a duplicate: the userland loader findings concern a different component.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
