# NKA-CLOSED-2026-170: Two vmap allocation helpers leak pages and the range on a mid loop failure, but neither has a live caller

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory buddy_alloc allocator api (alloc.rs, release.rs) |
| Location | kernel:src/memory/buddy_alloc/allocator/api/alloc.rs:30-36; kernel:src/memory/buddy_alloc/allocator/api/alloc.rs:49-55; kernel:src/memory/buddy_alloc/allocator/api/release.rs:64-68 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

allocate_pages and allocate_aligned return an error on a mid loop frame or mapping failure without unmapping the pages already mapped, freeing their frames or returning the virtual range.

## Why it is not a finding

True and without a security effect at this commit. In allocate_pages the range is taken at alloc.rs:30 and the loop returns on a frame or mapping failure with no rollback (kernel:src/memory/buddy_alloc/allocator/api/alloc.rs:30-36), and allocate_aligned has the same shape. The guarded variant rolls back (kernel:src/memory/buddy_alloc/allocator/api/guarded.rs:50-62). But no live caller exists. allocate_aligned has no caller. allocate_pages is reached only through the page allocator and the protected region manager (kernel:src/memory/page_allocator/manager/mapping.rs:23; kernel:src/memory/secure_memory/manager/helpers.rs:30), and a search for every function above them found no use outside their own modules. The live user of the vmap window, the kernel stack, uses the guarded calls (kernel:src/kernel_core/process_spawn/kernel_stack.rs:28). The early return in release.rs is reached only after a prior kernel mapping inconsistency.

## Routes tried

1. Read the loops and confirmed the missing rollback.
2. Searched for callers of allocate_aligned: only the definition and an unrelated method.
3. Followed each caller of allocate_pages up its chain (page allocator, protected region manager) and searched for use outside the modules: none.
4. Checked the live user of the vmap window: kernel stacks, which use the guarded calls with rollback.
5. Duplicate check: none found.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
