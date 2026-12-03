# NKA-CLOSED-2026-102: Clock fields from firmware are used without a range check in the bootloader's Unix-time conversion

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader handoff timing |
| Location | kernel:nonos-bootloader/src/handoff/timing.rs:25-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

get_uefi_time_epoch indexes a 12-entry table with month minus one and subtracts one from the day, with no range check on values returned by the firmware clock call.

## Why it is not a finding

The missing range check is true at the commit (kernel:nonos-bootloader/src/handoff/timing.rs:28-29, 39, 43). The only party that can return month 0, month above 12 or day 0 is the platform firmware's clock service, which the threat model trusts for boot, and common PC firmware validates the fields and returns an error that the loader maps to epoch 0 (timing.rs:45-46). The effect would be a boot-time panic (denial of boot by the firmware itself) or a wrong clock value. No capsule, syscall, network or boot media input reaches it. It is a robustness note worth fixing: check month and day ranges and return 0 on failure.

## Routes tried

1. Looked for a range check in the loader before the table index: none.
2. Looked for validation in the firmware interface crate: it returns the fields as they are.
3. Considered firmware validation: reference firmware rejects invalid fields, which stops the route there; other firmware was not checked.
4. Compared the attacker position with the threat model: firmware is in the boot trust base, so a party that controls the clock service gains nothing new.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
