# NKA-CLOSED-2026-048: CDC ACM notify ring accepting an empty xhci reply cannot happen because the xhci driver never answers success without a valid DCI

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | CDC ACM driver capsule, notification endpoint setup |
| Location | kernel:userland/capsule_driver_cdc_acm/src/notify.rs:32-38; kernel:userland/nonos_usbnet/src/xhci/call.rs:59-63 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The CDC ACM driver's ring() returns the first data byte of the xhci reply without checking the returned length, so an empty success reply would make it store DCI 0 as the notification endpoint.

## Why it is not a finding

The missing length check is real (kernel:userland/capsule_driver_cdc_acm/src/notify.rs:36-37) but the only party that answers the call never produces the bad reply. The success reply always carries the DCI in its first data byte (kernel:userland/capsule_driver_xhci/src/server/handlers/alloc_transfer_ring/reply.rs:21-28), and the handler filters out any DCI below 2 before it answers success (kernel:userland/capsule_driver_xhci/src/server/handlers/alloc_transfer_ring/configure.rs:44-47). Even a stored DCI 0 would be refused: INTERRUPT_IN rejects every even DCI with an invalid-argument status (kernel:userland/capsule_driver_xhci/src/server/handlers/interrupt_in.rs:32).

## Routes tried

1. Make driver.xhci0 answer success with no data: every success reply has the fixed length with the DCI present, and every other outcome is a nonzero status. Stopped.
2. Make the DCI in a success reply 0 or 1: the DCI is derived from the endpoint address and filtered to 2 or more before success. Stopped.
3. Use a stored DCI 0 anyway: INTERRUPT_IN refuses even DCIs, so there is no slot-context access and the driver ignores the error. Stopped.
4. Forged reply from a third capsule: replies reach only the inbox the caller's call recorded, and call() checks the magic and the request id. Not a route.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Hardening note only: require a returned length of at least 1 and an odd DCI of 3 or more in ring(), as the Bluetooth USB driver already does.
