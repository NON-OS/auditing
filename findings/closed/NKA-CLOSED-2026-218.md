# NKA-CLOSED-2026-218: igb driver returns DMA grants on a failed bring-up even when the bus master did not stop

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | igb network driver capsule (userland/capsule_driver_igb) |
| Location | kernel:userland/capsule_driver_igb/src/bring/finish.rs:36-41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

After a failed bring-up the driver discards the result of the stand-down that reports whether the NIC's bus master stopped, and gives back every DMA grant, so a device that keeps mastering could write into pages handed to someone else.

## Why it is not a finding

The observation is true at the commit: finish discards the stand-down result and calls release, which unmaps the four DMA grants before releasing the device (finish.rs:36-41; kernel:userland/capsule_driver_igb/src/setup/driver.rs:53-60). It has no added security effect. With an IOMMU in service the unmap removes the range from the device's domain before the frames are freed, and quarantines them if that fails (kernel:src/hardware/broker/dma/teardown.rs:31-38). Without an IOMMU the device can already reach all memory, which is the published informational item NKA-2026-030, so early free gives a hostile device nothing new. What remains is an ordering and robustness gap for a faulty device on an unconfined system, because the kernel's keep-for-wipe rule applies only to grants it drains itself (kernel:src/hardware/broker/dma/kept_rule.rs:25-27). Releasing the device first, or keeping grants mapped when the stand-down fails, would be a worthwhile fix.

## Routes tried

1. Followed the unmap in the kernel with an IOMMU in service: the device loses the range before the frames are freed.
2. Followed it with no IOMMU: the frames are freed at once, but the device already reaches all memory.
3. Checked the kernel's own release path: it stops bus master and keeps unconfined frames for a wipe, but the driver's order bypasses that.
4. Did not read the function that stops bus master in the release path and did not test a NIC that ignores the disable.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
