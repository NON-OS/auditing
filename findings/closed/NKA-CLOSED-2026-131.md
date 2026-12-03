# NKA-CLOSED-2026-131: The RSDP version 2 extended checksum sums a firmware-declared length over a 36-byte local copy

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 ACPI RSDP parsing |
| Location | kernel:src/arch/x86_64/acpi/tables/rsdp_extended.rs:33-42; kernel:src/arch/x86_64/acpi/parser/rsdp.rs:76-78 and 105-108 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said validate_extended_checksum builds a slice of the table's own length field starting at a 36-byte stack copy of the RSDP, with no upper bound, so a large length reads other stack memory or faults at boot.

## Why it is not a finding

The observation is true at the commit. The function checks only that the length is at least 36 (kernel:src/arch/x86_64/acpi/tables/rsdp_extended.rs:34-37), and both callers pass a by-value copy made with read_volatile (kernel:src/arch/x86_64/acpi/parser/rsdp.rs:76-78, 105-108), so a longer length reads past the local variable. It has no security effect: the result is only a boolean choosing the extended or the version 1 path, no data leaves the kernel and nothing is written, and the worst result is a boot-time page fault. Only firmware or the boot path that supplies the RSDP can set the length, which is the trust boundary of the firmware itself and it can already stop the boot. It is a latent correctness bug worth fixing by requiring length 36 and reading from the mapped firmware address.

## Routes tried

1. Looked for an upper bound on length before the sum in the function or either caller: none.
2. Checked whether the slice starts at the firmware mapping: no, it starts at the stack copy.
3. Looked for a less-trusted supplier of the RSDP: the address hint comes from the boot path only.
4. Checked status and published records for a duplicate: none; different from the SDT table case.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
