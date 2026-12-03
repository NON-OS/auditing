# NKA-CLOSED-2026-225: virtio-input abandon ignores a failed reset and unmaps the DMA grant before releasing the device

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | virtio-input driver capsule (userland/capsule_driver_virtio_input) |
| Location | kernel:userland/capsule_driver_virtio_input/src/setup/input.rs:51-58 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

After a failed bring-up the driver discards the result of the device reset, which polls only a fixed number of times, and unmaps its DMA grant before releasing the device, so a device that ignores reset could write to freed pages.

## Why it is not a finding

The observation is true at the commit: abandon discards the reset result and unmaps the grant before the device release (input.rs:51-58), and the reset gives up after 1000 polls (kernel:userland/nonos_virtio/src/common/reset.rs:25-55). The virtio-net driver discards its reset result in the same way (kernel:userland/capsule_driver_virtio_net/src/init/program_queues.rs:44-46). It has no added security effect. With an IOMMU in service the range is removed from the device before frames are freed (kernel:src/hardware/broker/dma/teardown.rs:31-38), and without one a device already reaches all memory, the published informational item NKA-2026-030. The early unmap only forgoes the kernel's keep-for-wipe rule for unconfined frames (kernel:src/hardware/broker/dma/kept_rule.rs:25-27). Releasing the device first, or checking the reset result, would be a worthwhile robustness fix.

## Routes tried

1. Followed the unmap with an IOMMU in service: the device faults and does not reach the frames.
2. Followed it with no IOMMU: the frames are freed at once but the device already reaches all memory.
3. Checked the kernel release path as a safeguard: it would keep unconfined frames for a wipe, which the early unmap forfeits.
4. Did not run a device that ignores reset, and did not re-read the bus master stop in the release path.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
