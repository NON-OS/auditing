# NKA-CLOSED-2026-224: virtio-gpu driver frees surface pages after unref even when detach backing failed

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | virtio-gpu driver capsule (userland/capsule_driver_virtio_gpu) |
| Location | kernel:userland/capsule_driver_virtio_gpu/src/display/limbo.rs:31-41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The driver unmaps a surface's DMA grant once the unref is answered OK, even if the earlier detach-backing request failed, so a device that keeps the backing attached could still access pages after they return to the kernel.

## Why it is not a finding

The observation is true at the commit: the attached flag is cleared only on a successful detach, but a successful unref unmaps the grant regardless (limbo.rs:31-41). It has no added security effect. With an IOMMU in service the teardown removes the range from the device's domain before freeing and quarantines the frames if that fails (kernel:src/hardware/broker/dma/teardown.rs:31-38). Without one, a bus master device can already reach all memory, and a virtio device's backend already owns guest memory, so nothing new is gained. Keeping the surface in limbo while the backing is attached would be a worthwhile robustness fix.

## Routes tried

1. Checked the driver for any other test of the attached flag before the unmap: none.
2. Followed the unmap in the kernel for a confined grant: removed from the IOMMU domain before frames are freed.
3. Followed it for an unconfined grant: freed at once, but the device already reaches all memory.
4. Did not read the IOMMU backend to confirm the invalidation wait.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
