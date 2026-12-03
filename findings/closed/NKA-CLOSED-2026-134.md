# NKA-CLOSED-2026-134: AMD IOMMU stray-writer scan does not flag a passthrough device table entry, but no code can create one

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | AMD IOMMU device table |
| Location | kernel:src/arch/x86_64/iommu/amd_vi/dte.rs:37-43,73-75; kernel:src/arch/x86_64/iommu/amd_vi/devtab/stray.rs:20-27 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the pre-enable scan that refuses device table entries allowing untranslated writes misses an entry with translation valid and mode 0, which the kernel itself treats as passthrough.

## Why it is not a finding

The observation is true at the commit. stray_writer flags only an entry that allows writes with translation valid clear (kernel:src/arch/x86_64/iommu/amd_vi/dte.rs:73-75), so the passthrough entry (kernel:src/arch/x86_64/iommu/amd_vi/dte.rs:37-43) passes the scan, and read-only untranslated entries pass too. It has no security effect because no writer of the table can produce such an entry. The table is allocated zeroed and filled with blocked entries (kernel:src/arch/x86_64/iommu/amd_vi/devtab/table.rs:35-52). The only write entry point is update_dte (kernel:src/arch/x86_64/iommu/amd_vi/devtab/entry.rs:29-55), whose callers write translated or blocked entries (kernel:src/arch/x86_64/iommu/amd_vi/domain/attach.rs:46-69; kernel:src/arch/x86_64/iommu/amd_vi/domain/block.rs:37; kernel:src/arch/x86_64/iommu/amd_vi/intr/table.rs:51-54). passthrough() has no caller other than a compile-time assertion. The scan runs just before enable with the table all blocked (kernel:src/arch/x86_64/iommu/amd_vi/bringup.rs:52-61; kernel:src/arch/x86_64/iommu/amd_vi/enable.rs:44). A DMA-capable device that rewrote the table before enable already has untranslated memory access, so the gap adds nothing. It is a defence-in-depth note worth fixing: make the scan use the same rule as the identity count.

## Routes tried

1. Looked for any kernel writer of a mode 0 entry with read or write permission: none among all update_dte callers.
2. Looked for a capsule route to a passthrough entry: attach builds translated entries only and refuses an entry whose mode is already nonzero (kernel:src/arch/x86_64/iommu/amd_vi/domain/attach.rs:41).
3. Considered tampering with the table before enable: only a DMA-capable device or firmware could, and either already has the access. Not tested on hardware.
4. Checked for a duplicate: the published finding about no IOMMU in service is a different bug.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
