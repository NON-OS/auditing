# NKA-CLOSED-2026-127: ACPI MADT and FADT are read at their declared length with only the start address range-checked

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 ACPI table parsers |
| Location | kernel:src/arch/x86_64/acpi/parser/madt/parse.rs:28-37; kernel:src/arch/x86_64/acpi/parser/fadt.rs:32-47; kernel:src/arch/x86_64/acpi/parser/phys.rs:22-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the MADT and FADT parsers use directmap, which checks only the start address, instead of mapped_table that checks the whole declared span as the DMAR parser does.

## Why it is not a finding

The observation is true at the commit. The MADT is sliced at min(length, 1 MiB) after a start-only check (kernel:src/arch/x86_64/acpi/parser/madt/parse.rs:29-37), and the FADT is copied at min(length, 1024) (kernel:src/arch/x86_64/acpi/parser/fadt.rs:33-45), while DMAR uses mapped_table (kernel:src/arch/x86_64/acpi/parser/other/dmar.rs:29). It has no security effect. Only firmware or a hypervisor writes the table pointers and lengths, and that party already controls the machine; the registry is filled once at boot (kernel:src/arch/x86_64/acpi/parser/init.rs:29-83). The loader maps the full 256 GiB window (kernel:nonos-bootloader/src/paging/map_directmap.rs:29-37), so a fault needs the span to cross that top. It is a robustness note worth fixing by routing both parsers through mapped_table.

## Routes tried

1. Checked whether the root table walker validates each entry span: only the start (kernel:src/arch/x86_64/acpi/parser/root_xsdt.rs:44-49).
2. Checked whether a fault is possible below 256 GiB: no, the loader maps the whole window.
3. Looked for a lower-privileged party that sets the addresses: none.
4. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
