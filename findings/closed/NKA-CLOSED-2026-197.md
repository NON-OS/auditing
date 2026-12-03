# NKA-CLOSED-2026-197: Firmware ACPI _SEG and _GPE integers are narrowed to 16 bits without a range check in the ACPI capsule

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_acpi (boot and embedded controller discovery) |
| Location | kernel:userland/capsule_acpi/src/boot/osc_host.rs:59-60; kernel:userland/capsule_acpi/src/ec/find.rs:69-70; kernel:src/hardware/broker/acpi/osc_grant.rs:63-68 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The ACPI capsule narrows the host bridge _SEG and the embedded controller _GPE values from 64-bit AML integers to 16 bits with a plain cast, so a table value such as 0x10001 is read as 1 and passed on to the kernel without any range check.

## Why it is not a finding

The observation is true at the commit: osc_host.rs:60 ends with 'as u16' on the _SEG integer and find.rs:70 maps the _GPE integer with 'g as u16'. It has no security effect. The only party that chooses these values is whoever supplies the ACPI tables, and that party can write the narrowed value directly, so the cast gives it nothing it did not already control. On the kernel side the grant is cut to the kernel claim, which is the constant 0 at this commit (osc_grant.rs:63-68), so no control is handed over for any segment. A GPE outside every block named by the firmware tables is only logged as not armed. It is still a small robustness note worth fixing: reject a value above 0xFFFF with a checked conversion instead of silently aliasing it, which matters if the claim constant ever becomes non-zero.

## Routes tried

1. Checked whether the kernel accepts a segment the table never named: only the acpi service owner may call, the segment and bus numbers must fit 16 bits, and the granted bits are cut to the kernel claim, which is 0, so the recorded grant carries no control.
2. Checked whether the truncation gives more than writing the value directly: it does not, because _SEG 0x10001 gives exactly what _SEG 1 gives, and the same holds for _GPE.
3. Checked the GPE arm path: it only arms a GPE held by a block from the FADT, on ports the kernel already granted for those blocks, and a GPE outside every block is reported as not armed.
4. Checked the store bounds (replacement by key and a cap of 64 entries), which hold whatever value is passed.
5. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
