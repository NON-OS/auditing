# NKA-CLOSED-2026-081: xHCI transfer length is masked to 17 bits, but every caller bounds it far below that

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_xhci TRB builders |
| Location | kernel:userland/capsule_driver_xhci/src/trb/set_transfer_length.rs:18-20; kernel:userland/capsule_driver_xhci/src/trb/builders/normal.rs:18-31; kernel:userland/capsule_driver_xhci/src/trb/builders/isoch.rs:26-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the TRB builders keep only 17 bits of the transfer length without error, so a request of 0x20000 bytes or more would program a shorter transfer than the caller believes.

## Why it is not a finding

The mask is real (kernel:userland/capsule_driver_xhci/src/trb/set_transfer_length.rs:18-20), but all seven call sites bound the length below 0x20000 before the builder runs. Bulk, stream bulk and polled bulk refuse a length of zero or above 4096 (kernel:userland/capsule_driver_xhci/src/controller/transfer/bulk/transfer.rs:39-41, kernel:userland/capsule_driver_xhci/src/controller/transfer/bulk/stream_transfer.rs:36-38, kernel:userland/capsule_driver_xhci/src/controller/transfer/bulk/poll.rs:48-50, kernel:userland/capsule_driver_xhci/src/protocol/limits.rs:52). Interrupt lengths come from a 16-bit field (kernel:userland/capsule_driver_xhci/src/controller/transfer/poll_interrupt_in/arm.rs:36, kernel:userland/capsule_driver_xhci/src/controller/interrupt_out.rs:39-41). Isochronous batches are bounded to 4034 bytes in and by 16-bit lengths out (kernel:userland/capsule_driver_xhci/src/controller/isoch/queue_in.rs:49, kernel:userland/capsule_driver_xhci/src/controller/isoch/inbound.rs:39-41, kernel:userland/capsule_driver_xhci/src/controller/isoch/tds.rs:36-40). A debug assertion would keep this true if a caller ever dropped its cap.

## Routes tried

1. A path passing a 32-bit length above 0x1FFFF: none found among the seven call sites of normal(), isoch() and set_transfer_length.
2. Completion accounting mismatch: moved() uses the same length that was programmed, so with no truncation the two agree (kernel:userland/capsule_driver_xhci/src/controller/transfer/bulk/transfer.rs:60-67).
3. Reaching the driver: only the 15 listed platform drivers can send to it, and none can pass a length above the caps (kernel:src/services/registry/held_lists.rs:55-71).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
