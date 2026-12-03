# NKA-CLOSED-2026-172: The DMA streaming map gives the first page's physical address for a whole buffer, but nothing calls it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory DMA allocator |
| Location | kernel:src/memory/dma/allocator/helpers.rs:59-78; kernel:src/memory/dma/allocator/streaming.rs:30-42 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that map_streaming hands the device the physical address of the first page for the whole size, without checking that following pages are physically adjacent.

## Why it is not a finding

The observation is true at the commit: needs_bounce_buffer tests each page for the 32 bit limit and alignment only, with no adjacency test, and it counts pages without the in-page offset (helpers.rs:65). streaming.rs:40-41 then uses one translated address for the whole size, with no size check on that path. It has no security effect because no caller exists outside src/memory/dma, and capsule DMA uses the broker path (kernel:src/kernel_core/init/memory/setup.rs:69-73). It also lacks the initialised check, so that gate does not stop it, but there is nothing that calls it. It is a latent defect worth fixing or removing.

## Routes tried

1. Searched for callers of map_streaming, its checked variant and the allocator object outside src/memory/dma: none.
2. Checked the capsule DMA syscall path: not this API.
3. Compared with the published findings list: the DMA without an IOMMU finding is a different issue.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
