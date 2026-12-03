# NKA-CLOSED-2026-103: Bootloader ACPI table walk underflows the table length and dereferences unvalidated firmware addresses

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader ACPI discovery |
| Location | kernel:nonos-bootloader/src/hardware/acpi/find.rs:34-66 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

find_in_xsdt and find_in_rsdt compute the entry count as length minus 36 with no lower bound, build a slice from it, and dereference every entry address with no range check. Table checksums are not verified.

## Why it is not a finding

The defects are true at the commit (kernel:nonos-bootloader/src/hardware/acpi/find.rs:37, 51 subtract 36 unchecked; :64 dereferences each entry). The only source of the bytes is the firmware's configuration table, which is part of the boot trust base. A party able to forge it already runs with firmware privilege before the loader and can stop boot directly. The walk only reads and sums, and its output is a processor count, so there is no write and no disclosure. No capsule, syscall, network or boot media input feeds it. It is a robustness note worth fixing: reject short or oversized lengths, verify checksums and use checked subtraction.

## Routes tried

1. Looked for a length check before the subtraction: none.
2. Looked for a table checksum check before use: only entries are validated.
3. Looked for a non-firmware source of the tables (media override, installed configuration table): none found in the loader source.
4. Looked for a write or disclosure primitive: none, the walk reads and compares only.
5. Compared the attacker position with the threat model: platform firmware is trusted for boot.
6. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
