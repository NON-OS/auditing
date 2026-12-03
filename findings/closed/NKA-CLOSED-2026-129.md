# NKA-CLOSED-2026-129: Several ACPI table loaders check only the start address of a table before reading its declared length

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 ACPI table loaders |
| Location | kernel:src/arch/x86_64/acpi/parser/other/srat.rs:34-41; kernel:src/arch/x86_64/acpi/parser/other/raw_table.rs:21-30; kernel:src/arch/x86_64/acpi/parser/phys.rs:26-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the SRAT, SLIT, HMAT, LPIT, WDAT and raw-table loaders use directmap, which checks only the start address, then read up to 1 MiB from the header length, so a long length could run past mapped memory and fault.

## Why it is not a finding

The observation is true for the start-only check at the commit (kernel:src/arch/x86_64/acpi/parser/other/srat.rs:34-41 and kernel:src/memory/unified/translate.rs:31-37), but most of the fault claim does not hold. The bootloader maps the whole 256 GiB window including holes (kernel:nonos-bootloader/src/paging/map_directmap.rs:30-37), and mapped_table uses the same 256 GiB bound, so the only extra protection it gives is for a table at the very top edge. Lengths above 1 MiB are refused before the checksum (kernel:src/arch/x86_64/acpi/tables/sdt/header.rs:44-47). The remaining edge case is a table placed within 1 MiB of 256 GiB, which could halt the boot. It has no security effect because only firmware or whoever supplies the ACPI tables chooses those addresses, and that party can already stop the boot. It is a code-quality note worth fixing by using mapped_table and correcting the comments.

## Routes tried

1. Checked whether the direct map is sparse below 256 GiB: no, it is mapped linearly.
2. Compared mapped_table with directmap at run time: the same bound, apart from the span end.
3. Checked whether a length above 1 MiB can be summed: no, it is refused.
4. Looked for a less-trusted party that sets the address: none.
5. Checked status and published records for a duplicate: none; a different subject from NKA-2026-023.
6. Not tested: whether reading an MMIO hole through the cacheable mapping could cause a hardware error on real hardware.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
