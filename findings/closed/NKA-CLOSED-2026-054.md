# NKA-CLOSED-2026-054: Single kept receive batch in the igb and igc drivers has only one batch caller at this commit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | igb and igc network driver capsules, OP_RX_BATCH |
| Location | kernel:userland/capsule_driver_igb/src/server/handlers/rx_batch.rs:57-69; kernel:userland/capsule_driver_igc/src/server/handlers/rx_batch.rs:56-68 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The igb and igc drivers keep one receive batch for the whole server loop, so a second caller's batch request with a different sequence number would take frames off the ring, overwrite the kept batch and make the first caller lose its unacknowledged frames.

## Why it is not a finding

The single slot is real (kernel:userland/capsule_driver_igb/src/server/handlers/rx_batch.rs:57-69), but the precondition, a second caller sending OP_RX_BATCH, does not hold. Only net.core and net.l2 are admitted to the cards (kernel:src/services/registry/held_cards.rs:23-33, gate in kernel:src/services/registry/held_gate.rs:31-40), and net.l2's card client defines only the MAC, transmit and receive-packet operations 3, 4 and 5 (kernel:userland/capsule_net_l2/src/nic_client/wire.rs:28-30), so net.core is the only batch caller.

## Routes tried

1. Does net.l2 send OP_RX_BATCH: no, its client has no operation 6.
2. Any other sender: refused by the kernel held list.
3. Process id reuse so a stale kept batch is replayed: pids come from a monotonic counter with an active-pid skip (kernel:src/process/core/table/pid.rs:23-41), and the new process would still have to own net.core. Not a practical route.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Residual not traced: whether net.l2 and net.core could be bound to the same card at once, in which case net.l2's single-frame receive would take frames from the ring net.core batches from. Both belong to the wired stack.
