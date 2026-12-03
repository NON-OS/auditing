# NKA-CLOSED-2026-135: VT-d page table walk ignores the large-page bit on intermediate entries, but no large leaf is ever written

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | VT-d second-level page tables |
| Location | kernel:src/arch/x86_64/iommu/tables/walk/create.rs:45-56; kernel:src/arch/x86_64/iommu/tables/walk/lookup.rs:27-34 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the VT-d second-level walks treat any present intermediate entry as a pointer to the next table without testing the large-page bit, so a large leaf could be followed as a table and written into.

## Why it is not a finding

The observation is true at the commit. The create and lookup walks accept any present entry as a table pointer (kernel:src/arch/x86_64/iommu/tables/walk/create.rs:49-50; kernel:src/arch/x86_64/iommu/tables/walk/lookup.rs:29-32) while the release walk does test the bit (kernel:src/arch/x86_64/iommu/tables/release_walk.rs:28). It has no security effect because nothing writes a large leaf. SL_LARGE is set only when map_identity is given a leaf level above 1 (kernel:src/arch/x86_64/iommu/mapping/map_identity.rs:47-53), and its only caller passes 1 (kernel:src/arch/x86_64/iommu/unit/bringup/domain.rs:48). The leaf and table constructors never set bit 7 (kernel:src/arch/x86_64/iommu/tables/sl_pte.rs:54-72), and capsule mapping paths create 4 KiB leaves only. The AMD walk is separate and checks the next level (kernel:src/arch/x86_64/iommu/amd_vi/domain/walk.rs:27-56). It is a robustness note worth fixing: stop on a large entry above level 1 in both walks, or refuse leaf levels above 1 in map_identity.

## Routes tried

1. Searched for any caller of map_identity with a leaf level above 1 under any feature: none.
2. Searched for another writer of SL_LARGE or a raw bit 7 write in the table and mapping code: none.
3. Checked whether the AMD IOMMU walk has the same defect: it does not.
4. Checked for a duplicate among published findings: none matched.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
