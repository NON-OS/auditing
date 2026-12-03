# NKA-CLOSED-2026-126: ACPI AML copy checks only the start address of a firmware table, not its declared length

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 ACPI AML extractor |
| Location | kernel:src/arch/x86_64/acpi/aml/tables.rs:57-86; kernel:src/memory/unified/translate.rs:31-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said copy_aml_block validates only the start address of the DSDT or SSDT, then copies up to 2 MiB using the length from the table header, so a hostile length could read past the mapped direct map.

## Why it is not a finding

The observation is true at the commit. directmap(phys) tests only that the start is below DIRECTMAP_SIZE (kernel:src/memory/unified/translate.rs:31-37), the header length is checked only against 36 bytes and 2 MiB (kernel:src/arch/x86_64/acpi/aml/tables.rs:63-67), and the copy at lines 83-86 runs on that length; the sibling helper mapped_table checks the whole span (kernel:src/arch/x86_64/acpi/parser/phys.rs:29-37) but is not used here. It has no security effect. The addresses and lengths come only from the ACPI tables written by firmware or a hypervisor, which already controls the machine before the kernel runs, and no capsule, syscall or device input reaches them after boot. The bootloader maps the whole 256 GiB window (kernel:nonos-bootloader/src/paging/map_directmap.rs:29-37), so a fault needs the span to cross 256 GiB, a boot-time halt the table supplier could cause anyway. It is a code-quality gap worth fixing by using mapped_table and correcting the comment at tables.rs:79-82.

## Routes tried

1. Looked for an earlier span check on the DSDT or SSDT address: none found.
2. Checked whether the direct map has unmapped holes below 256 GiB: the loader maps all of it, so a fault needs the span to cross the top.
3. Looked for a lower-privileged party that can set the table: none, the tables are fixed at boot.
4. Checked status and published records for a duplicate: none, it is a sibling of the MADT and FADT case.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
