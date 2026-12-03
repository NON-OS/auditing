# NKA-CLOSED-2026-078: Virtio network driver serves receive and transmit operations to any sender, but the kernel admits only the two network stack services

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_virtio_net server, kernel registry held gate |
| Location | kernel:userland/capsule_driver_virtio_net/src/server/runner.rs:36-50; kernel:userland/capsule_driver_virtio_net/src/server/dispatch.rs:36-49; kernel:userland/capsule_driver_virtio_net/src/server/handlers/rx_batch.rs:43-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the virtio network driver runs its receive and transmit handlers with no caller check, so any process able to send to its inbox could drain frames, inject frames, or make another process's kept receive batch lose frames.

## Why it is not a finding

The driver side is as described, but the kernel holds the driver to net.core and net.l2 on every send path. driver.virtio_net0 is a wired card (kernel:src/services/registry/nics.rs:42), whose callers are the wired stack list (kernel:src/services/registry/held_cards.rs:23-33, kernel:src/services/registry/held.rs:53-59). A send by name needs caller_may_reach, which needs the caller to own one of those services (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/held_gate.rs:31-40, kernel:src/services/registry/peers_check.rs:44-49,54-63). A send by pid applies every served endpoint's hold to the inbox (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:48, kernel:src/services/registry/peers_inbox.rs:29-34). Only the two trusted stack services can interfere with each other, which is not a boundary between less-trusted parties. Defence in depth: have the driver bind to one stack service and key the kept batch per sender.

## Routes tried

1. Unprivileged capsule with IPC, no peer list, by name: refused at kernel:src/syscall/microkernel/ipc/send_address.rs:54.
2. The same by pid: refused at kernel:src/syscall/microkernel/ipc/send_to_pid.rs:48.
3. Kernel-sourced or zero-pid messages: skipped by the runner (kernel:userland/capsule_driver_virtio_net/src/server/runner.rs:37-41).
4. net.core and net.l2 interfering with each other's kept batch: reachable only between the two stack services, so it is not a privilege boundary.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
