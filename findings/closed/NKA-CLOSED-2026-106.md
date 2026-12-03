# NKA-CLOSED-2026-106: The loader's relocatable-image path does not check that the entry point lies inside the loaded image

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader ELF loader |
| Location | kernel:nonos-bootloader/src/loader/core/dynamic.rs:76-81; kernel:nonos-bootloader/src/loader/core/exec/placement.rs:66 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The relocatable (ET_DYN) load route computes the entry address from the ELF header without checking it against the allocated image, while the fixed-address route does check.

## Why it is not a finding

The missing check is true at the commit: kernel:nonos-bootloader/src/loader/core/dynamic.rs:77-81 only checks for u64 overflow, while kernel:nonos-bootloader/src/loader/core/exec/placement.rs:66 checks the range on the other route. It has no security effect because the verification and attestation steps run on the same image before it is loaded (kernel:nonos-bootloader/src/entry/pipeline.rs:38-41), and an image that is not enrolled is refused (kernel:nonos-bootloader/src/boot/attestation/kernel_gate.rs:53-59). The release kernel target is static and not position independent (kernel:x86_64-nonos.json:31-34), so it takes the fixed-address route. Whoever signs a relocatable image already chooses all kernel code. The related arithmetic claim is bounded by the 512 MiB size cap. It is a robustness note worth fixing.

## Routes tried

1. Looked for an entry range check in the relocatable route and its caller: none.
2. Looked for a later check before the jump: only a canonical and minimum-address check.
3. Traced verify-before-load order: the image is verified and attested before loading.
4. Checked whether the shipped image takes this route: it does not, it is built static.
5. Checked the arithmetic sub-claims: the size is capped before the addition.
6. Checked the published findings for a duplicate: the userland loader findings concern a different component.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
