# NKA-CLOSED-2026-180: The region manager's union check merges non-adjacent regions, but nothing calls the region manager

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel memory region manager |
| Location | kernel:src/memory/region/types/mem_region_ops.rs:25-29; kernel:src/memory/region/manager/operations.rs:22-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The adjacency test in MemRegion::union can never reject two regions of the same type, so merging free regions could cover a gap and make the gap allocatable.

## Why it is not a finding

Informational. The observation is true at the commit. The guard at kernel:src/memory/region/types/mem_region_ops.rs:25 needs self.end() < other.start and other.end() < self.start at the same time, which cannot hold for valid regions, so union returns Some for any two regions of the same type (lines 22-24 are the only reject) and merge_adjacent_free_regions accepts each result (kernel:src/memory/region/manager/operations.rs:29-31). But no code outside src/memory/region calls this manager, so no capsule, device or boot path can reach it, and nothing is gained. It is a latent defect in unused code worth fixing: change the guard to use or, or delete the module.

## Routes tried

1. Re-checked the arithmetic of the guard: both halves cannot be true together, so the claim about the code holds.
2. Searched src/ for callers of the region manager API (add_region, allocate_region, merge_free_regions and related names) outside src/memory/region and found none. Hits elsewhere are other types, such as the frame allocator's add_region.
3. Checked that the module's re-exports in kernel:src/memory/mod.rs do not expose it and that boot init uses a different heap region function.
4. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
