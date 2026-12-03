# NKA-CLOSED-2026-216: Intel I219 transmit flush points a descriptor at the ring itself, so the ring address could appear in a frame

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | e1000e network driver capsule (userland/capsule_driver_e1000e) |
| Location | kernel:userland/capsule_driver_e1000e/src/init/flush_tx.rs:37-52 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The transmit ring flush used for some I219 parts builds a descriptor whose buffer is the transmit ring, so a 512 byte frame containing the ring's device address might be sent on the wire and seen by an on-link observer.

## Why it is not a finding

The observation is true at the commit: the flush descriptor uses the ring address as its buffer, with length 512 and only the checksum insert command bit (flush_tx.rs:37-52). It has no demonstrated security effect. The ring is zeroed before the flush (kernel:userland/capsule_driver_e1000e/src/init/tx_setup.rs:39-42), so the 512 bytes are the descriptor itself plus zeros, and the only value that could appear is one device address, which is an IOVA when an IOMMU is in service and a physical address otherwise (kernel:src/hardware/broker/dma/map/bus_window.rs:41-52). The descriptor has no end of packet bit, and a MAC reset follows (kernel:userland/capsule_driver_e1000e/src/init/reset_part.rs:41-47), so no frame was shown to be sent. No network input or request selects this path. This matches the approach used by the Linux driver. Pointing the descriptor at a zeroed buffer slot would be a worthwhile hardening change.

## Routes tried

1. Checked the frame content: the ring is zeroed first, so only the descriptor's own address would be present.
2. Checked whether a frame leaves the part: no end of packet bit and a reset follows, but silicon behaviour could not be settled by reading.
3. Checked who can trigger the path: only the part's own ring status during a reset of a running driver, no request or network input.
4. Checked for a duplicate: the related published item covers DMA reach without an IOMMU and is a different issue.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
