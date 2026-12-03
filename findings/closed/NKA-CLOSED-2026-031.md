# NKA-CLOSED-2026-031: Frame release zeroes a full frame from the address as given before the free is validated

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel physical frame allocator |
| Location | kernel:src/memory/frame_alloc/manager/alloc.rs:33-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

deallocate_frame zeroes 4096 bytes from the address as passed, before aligning it down and before checking ownership. A caller passing an address inside a frame, or a frame it does not own, could clear memory that belongs to a neighbouring frame or another owner.

## Why it is not a finding

The ordering weakness is real, but no caller passes an address that is not a frame base. The munmap syscall rejects addresses that are not page aligned (kernel:src/syscall/microkernel/memory/munmap.rs:28-30), and the frames it frees come from the page-table entry address field (kernel:src/memory/paging/constants/pte_funcs.rs:38-40), which is a frame base. The wrong-owner case does not hold either: a frame owned by someone else has its bit set, so the free succeeds and no early zeroing is needed to explain the damage. What remains is an informational hardening note: validate ownership first, then zero.

## Routes tried

1. Checked the unaligned address route from the syscall path: munmap rejects unaligned addresses, bounds to user space, and refuses device windows and the clock page (kernel:src/syscall/microkernel/memory/munmap.rs:28-47); the freed value comes from remove_mapping via pte_address, a frame base.
2. Grepped every caller of deallocate_frame in src and traced the values passed: all come from allocate_frame, unmap_page or pte_address. None passes an in-frame address. Not traced in full: the buddy release path and the IOMMU table frames, which also originate from allocate_frame in the code read.
3. Checked the claim that a double or wrong free zeroes another owner's frame before FrameNotAllocated: a frame in use by another owner has its bit set, so the free succeeds (kernel:src/memory/phys/allocator/alloc.rs:71-78) and that error is not returned. The damage there is the wrong free itself, not the ordering.
4. Looked for a user-mappable page kind that reaches munmap with a frame outside the allocator range but inside the direct map: none found. Not exhaustively traced across every page type.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: informational. Fix direction is to align down and validate ownership first, or to zero inside the free under the allocator lock after the bit test.
