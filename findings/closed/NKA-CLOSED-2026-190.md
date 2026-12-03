# NKA-CLOSED-2026-190: The TPM driver maps buffer addresses from the part and firmware without a RAM check, but only the TPM or firmware can supply them

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel TPM CRB driver |
| Location | kernel:src/security/tpm/crb/buffer.rs:34-47; kernel:src/security/tpm/crb/area.rs:44-63,97-101; kernel:src/security/tpm/mmio/map.rs:70-77 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The command buffer address read from the TPM's registers, and the control area address from the ACPI table, are mapped and written without checking that they are not RAM.

## Why it is not a finding

Informational. The observation is true at the commit: read_buffer refuses only a zero size, a size over 0x10000 and a zero address (kernel:src/security/tpm/crb/buffer.rs:34-47), map_region checks only for overflow (kernel:src/security/tpm/mmio/map.rs:70-77), and the memory mapper below it has no RAM test; the broker gate named in a comment has no code on the path. But the address is supplied only by the TPM part's own registers or by the firmware's ACPI table. No capsule or syscall can set it. The threat model assumes the TPM behaves as its specification says, and firmware already controls all memory before the kernel starts. So nothing is gained by a party in scope. Refusing addresses that fall in RAM would be a worthwhile robustness fix.

## Routes tried

1. Traced the address from the register read through map_region to the device mapping call and found no RAM or reserved range test.
2. Checked the control area path from the ACPI table, which has the same property and the same source.
3. Checked that the command write is bounded by the buffer size.
4. Checked that no syscall writes these values.
5. Compared with the threat model assumptions and found a spec-following part is assumed.
6. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
