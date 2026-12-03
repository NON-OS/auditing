# NKA-CLOSED-2026-195: The ACPI capsule sizes an allocation from a firmware length, but only firmware can set it and the worst effect is a capsule abort

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | userland ACPI capsule, APEI reader |
| Location | kernel:userland/capsule_acpi/src/apei/read.rs:34-38,57; kernel:userland/capsule_acpi/src/apei/phys.rs:48-53 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A status block length from firmware tables drives a vector allocation of up to about 4 GiB in the ACPI capsule with no capsule side cap.

## Why it is not a finding

Informational. The observation is true at the commit: read_block requests min(20 plus data length, block length) bytes (kernel:userland/capsule_acpi/src/apei/read.rs:34-38) and Phys::bytes collects them into one Vec (kernel:userland/capsule_acpi/src/apei/phys.rs:48-53) with no ceiling. But the block length comes from the HEST or BERT table author, which is firmware or the boot media and sits upstream of the kernel in the trust order. No capsule, syscall or network input sets it. The worst effect is that the ACPI capsule aborts on allocation failure, since it builds with panic abort, which is a denial of service by a party that can already stop the boot. A fixed ceiling and a fallible allocation would be a robustness fix.

## Routes tried

1. Confirmed there is no cap in the capsule.
2. Read the kernel grant path and found it checks wrap, memory kind and quota but not length, so a large window can be granted; whether a 4 GiB mapping succeeds was not tested.
3. Checked who controls the length and found only the table author, consistent with earlier firmware only closures.
4. Noted a device that could write the status block is still capped by the table's block length.
5. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
