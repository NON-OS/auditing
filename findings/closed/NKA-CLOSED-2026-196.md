# NKA-CLOSED-2026-196: The ACPI capsule writes volatile values at firmware addresses without an alignment check, but the release build has no precondition check and only firmware chooses the address

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | userland ACPI capsule, APEI reader |
| Location | kernel:userland/capsule_acpi/src/apei/phys.rs:60-71; kernel:userland/capsule_acpi/src/apei/read.rs:56-64 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Phys::write does write_volatile at an address from firmware without the alignment its comment assumes, which is undefined behaviour and could panic in a build with precondition checks.

## Why it is not a finding

Informational. The observation is true at the commit: Phys::write casts to a u32 or u64 pointer and calls write_volatile, and the comment about alignment is not enforced (kernel:userland/capsule_acpi/src/apei/phys.rs:60-71; call sites at kernel:userland/capsule_acpi/src/apei/read.rs:61,64). But the capsule is built in release mode without debug assertions (kernel:userland/capsule_acpi/Cargo.toml:40-45), so the precondition check is compiled out and the store happens as one x86-64 write. The address is chosen only by the firmware table author, and the kernel grant rule bounds the target to reserved, NVS or reclaim memory. Nothing is gained. Returning false when the address is not aligned, and fixing the comment, would be a robustness fix.

## Routes tried

1. Confirmed no alignment check in Phys::write or its callers.
2. Checked the build profile for the capsule and found no debug assertions, so ub_checks is off in the shipped image; only a dev profile build could panic.
3. Checked the mapping covers the write span and that the kernel broker rule bounds the target.
4. Checked who sets the address and found only firmware, as in the related closed case.
5. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
