# NKA-CLOSED-2026-077: Virtio GPU surface creation does not compare the mapped length, but the kernel never returns a short mapping

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_virtio_gpu display surface, kernel DMA map |
| Location | kernel:userland/capsule_driver_virtio_gpu/src/display/surface.rs:44-50; kernel:userland/capsule_driver_virtio_gpu/src/display/show.rs:40-46; kernel:userland/capsule_driver_virtio_gpu/src/display/cursor.rs:104-115 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said surface creation checks the DMA map return code, the user address and the device address but not the mapped length, so a kernel that returned a shorter mapping would make later writes out of bounds.

## Why it is not a finding

The local fact is true: the capsule does not compare map.length (kernel:userland/capsule_driver_virtio_gpu/src/display/surface.rs:47-50). But the kernel has no short-success path. The syscall builds its output only from an Ok result (kernel:src/syscall/microkernel/dma/map.rs:53-68), and the broker returns a result whose length is exactly the requested length (kernel:src/hardware/broker/dma/map/transaction.rs:73), mapping all of it or failing with rollback (kernel:src/hardware/broker/dma/map/transaction.rs:27-74, kernel:src/hardware/broker/dma/map/install.rs:42-51). Lengths that are zero, not a page multiple or over the class ceiling are refused with an error (kernel:src/hardware/broker/dma/map/validate.rs:52-54,67-73). The remaining point is an informational hardening inconsistency: other call sites do compare the length. No security effect at this commit.

## Routes tried

1. A short success from the kernel: none, the Ok result carries the requested length (kernel:src/hardware/broker/dma/map/transaction.rs:73).
2. Stale address fields with a negative return code: the return code is checked first and the output is written only on success (kernel:userland/capsule_driver_virtio_gpu/src/display/surface.rs:48, kernel:src/syscall/microkernel/dma/map.rs:58-64).
3. A product that overflows to make the length small: the length is a 64-bit product of two 32-bit values times four (kernel:userland/capsule_driver_virtio_gpu/src/display/surface.rs:44), and a huge length is refused by validate (kernel:src/hardware/broker/dma/map/validate.rs:71).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
