# NKA-CLOSED-2026-136: Legacy PCI bus scan loop bound truncates to zero, but the module is never called

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 PCI scan module |
| Location | kernel:src/arch/x86_64/pci/scan_core.rs:26; kernel:src/arch/x86_64/pci/constants_general.rs:17 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the PCI bus scan loops over 0..MAX_PCI_BUSES as u8 with the constant set to 256, so the range is empty and the scan finds no device.

## Why it is not a finding

The observation is true at the commit. The cast binds tighter than the range operator, so the bound is 256u16 as u8, which is 0 (kernel:src/arch/x86_64/pci/scan_core.rs:26; kernel:src/arch/x86_64/pci/constants_general.rs:17), and the device cache stays empty (kernel:src/arch/x86_64/pci/scan_state.rs:25). It has no security effect because nothing runs or reads this module. It is reached only through arch::nonos_boot::init_early (kernel:src/arch/nonos_boot.rs:22,32), which has no caller. The live PCI stack is kernel:src/bus/pci and kernel:src/drivers/pci, started from kernel:src/boot/main/core_init/init_core_systems.rs:52, and the IOMMU reads devices from that stack (kernel:src/arch/x86_64/iommu/own_id_read.rs:19). No attacker supplies the value. It is a code-quality note worth fixing: iterate 0..=255 or delete the unused module.

## Routes tried

1. Checked the operator precedence of the range and the cast: it holds, and the candidate's own standalone compile agrees.
2. Looked for another bus bound that would make the loop non-empty: the loop at scan_core.rs:24-42 is the only one.
3. Searched for any caller or reader of this module's device cache outside the module, including security decisions in the IOMMU or DMA claims: none.
4. Checked for a duplicate among published findings: none matched.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
