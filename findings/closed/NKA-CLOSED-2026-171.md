# NKA-CLOSED-2026-171: The DMA coherent allocator gives one physical address for a buffer built from separate frames, but nothing calls it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory DMA allocator |
| Location | kernel:src/memory/dma/allocator/coherent.rs:31-62; kernel:src/memory/phys/allocator/alloc.rs:39-51 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that allocate_coherent allocates one frame per page, then reports only the first frame's address for the whole buffer, so a device could DMA into unrelated frames. The error paths also leak frames and address space.

## Why it is not a finding

The observation is true at the commit: frames come one at a time (coherent.rs:41-50), phys_addr is the first frame (coherent.rs:51), and the allocator is a next-fit scan with no contiguity guarantee. The error returns at coherent.rs:42,44-47,54 do leak. It has no security effect because nothing reaches it. allocate_coherent returns NotInitialized unless the allocator was initialised (coherent.rs:31-33), and the init function (kernel:src/memory/dma/allocator/api.rs:29-34) and the allocation functions have no caller outside src/memory/dma. Capsule DMA goes through the hardware broker instead (kernel:src/kernel_core/init/memory/setup.rs:69-73). It is worth fixing or removing before anyone wires it up.

## Routes tried

1. Looked for callers of the allocate and init functions across the whole tree outside src/memory/dma: none.
2. Checked the NotInitialized gate: the flag is set only by the init function that nobody calls (kernel:src/memory/dma/allocator/core.rs:43-52).
3. Checked the capsule DMA syscall path: it uses the broker, not this API.
4. Checked that the frames are not guaranteed adjacent: the bitmap scan depends on earlier frees and other allocations.
5. Compared with the published findings list: the DMA without an IOMMU finding is a different issue.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
