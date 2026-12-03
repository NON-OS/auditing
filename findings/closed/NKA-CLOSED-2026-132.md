# NKA-CLOSED-2026-132: ACPI SLIT distance accessors trust the firmware locality count but have no caller

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ACPI SLIT table accessors |
| Location | kernel:src/arch/x86_64/acpi/tables/slit/numa.rs:29-39; kernel:src/arch/x86_64/acpi/tables/slit/table.rs:35-74 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the SLIT helper code reads a locality count from the firmware table and uses count times count as a length and an index without comparing it to the table length, so a large count could overflow or read past the table.

## Why it is not a finding

The observation is true at the commit. NumaDistances::from_slit reads count*count bytes after the struct with no comparison to the table length (kernel:src/arch/x86_64/acpi/tables/slit/numa.rs:29-38), and Slit::distance, is_valid and is_symmetric index from*count+to the same way (kernel:src/arch/x86_64/acpi/tables/slit/table.rs:35-74). It has no security effect because nothing calls this code. Outside the slit folder and extracted proof copies, the only mention is a re-export at kernel:src/arch/x86_64/acpi/mod.rs:54. The SLIT that the kernel really parses goes through parse_slit (kernel:src/arch/x86_64/acpi/parser/other/numa_extra.rs:36-50), which uses slit_matrix::matrix, caps the count to 1..=256 and slices inside the checksummed table (kernel:src/arch/x86_64/acpi/parser/other/slit_matrix.rs:34-39); numa_distance bounds both indexes (numa_extra.rs:53-58). Only platform firmware supplies a SLIT, and it gains nothing from an unused API. It is a code-quality note worth fixing: delete the unused accessors or make them check the count against the table length.

## Routes tried

1. Searched all Rust files in the source tree, userland and bootloader for callers of Slit, NumaDistances, from_slit, is_symmetric and matrix_size: only a re-export and proof extraction copies were found.
2. Checked whether the live SLIT parser has the same defect: it does not, because it caps the count at 256 and slices inside the table.
3. Checked for a duplicate among published findings by content: none matched.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
