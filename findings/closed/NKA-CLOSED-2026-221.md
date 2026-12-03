# NKA-CLOSED-2026-221: ixgbe driver returns DMA grants on a failed bring-up even when the bus master did not stop

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ixgbe network driver capsule (userland/capsule_driver_ixgbe) |
| Location | kernel:userland/capsule_driver_ixgbe/src/bring/finish.rs:36-40 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

After a failed bring-up the driver discards the result that says whether the NIC's bus master stopped and gives back every grant, although its own comment says grants should go back only after it stopped.

## Why it is not a finding

The observation is true at the commit: finish discards the stand-down result and calls release, which unmaps the DMA grants first and releases the device last (finish.rs:36-40; kernel:userland/capsule_driver_ixgbe/src/setup/driver.rs:53-60), and the kernel stops bus master only at device release (kernel:src/hardware/broker/give_back.rs:28-36). It has no added security effect. With an IOMMU in service the teardown removes the device's range before frames are reused (kernel:src/hardware/broker/dma/teardown.rs:31-38). Unconfined mapping exists only under a development opt-in (kernel:src/hardware/broker/confine/map.rs:44-46), and a hostile device without an IOMMU already reaches all memory, the published informational item NKA-2026-030. What remains is a fault tolerance gap for a faulty device on an unconfined system. Releasing the device first, or keeping grants mapped on a failed stop as the iwlwifi bring-up does, would be a worthwhile fix.

## Routes tried

1. Followed the unmap with an IOMMU in service: the device loses access before reuse, and frames are quarantined if that fails.
2. Followed it for an unconfined grant: the frames are freed at once, as the kept-frames rule keeps only grants drained by release.
3. Checked how unconfined grants arise: only under the development opt-in, otherwise the map fails.
4. Checked the hostile device case: it adds nothing to NKA-2026-030.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
