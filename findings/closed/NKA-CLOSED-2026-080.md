# NKA-CLOSED-2026-080: xHCI driver serves Enable Slot and Port Status without an owner check, but the kernel admits only fifteen platform USB drivers to it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_xhci server, kernel registry held gate |
| Location | kernel:userland/capsule_driver_xhci/src/server/route.rs:32-38; kernel:userland/capsule_driver_xhci/src/server/handlers/enable_slot.rs:23-47; kernel:userland/capsule_driver_xhci/src/server/handlers/port_status.rs:53-59; kernel:userland/capsule_driver_xhci/src/server/mux_slots.rs:33-44; kernel:userland/capsule_driver_xhci/src/server/sweep.rs:32-42 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said any capsule that can message the xHCI driver can exhaust controller slots with Enable Slot and clear another driver's port change bits with Port Status, which would deny USB enumeration to other drivers.

## Why it is not a finding

For the stated less-trusted capsule the kernel holds driver.xhci0 to a fixed list of 15 platform USB class, hub and Bluetooth drivers (kernel:src/services/registry/held_lists.rs:55-71, kernel:src/services/registry/held_table.rs:47, kernel:src/services/registry/usb_hosts.rs:29-30). By name the send needs the caller to own one of them (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/held_gate.rs:31-40, kernel:src/services/registry/peers_check.rs:44-49,54-63), and by pid the inbox hold applies to every served endpoint (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:48, kernel:src/services/registry/peers_inbox.rs:29-34). The driver facts are true: those operations are served before the holder check, with no per-sender cap, and slots are freed only by the owner or when its pid is dead. They are informational: a compromised listed driver could exhaust slots or consume change bits, but it already holds USB access, and a person plugging in many devices can cause the same denial.

## Routes tried

1. Unprivileged capsule with IPC calling driver.xhci0 Enable Slot by name: refused at kernel:src/syscall/microkernel/ipc/send_address.rs:54.
2. The same by pid: refused at kernel:src/syscall/microkernel/ipc/send_to_pid.rs:48.
3. A listed driver looping Enable Slot while alive: holds the slots, since the sweep only frees on death (kernel:userland/capsule_driver_xhci/src/server/sweep.rs:32-42); this is the informational residual.
4. Port Status change-bit consumption: any listed client can clear them for all, which is also a race between legitimate clients and not a boundary crossing (kernel:userland/capsule_driver_xhci/src/server/handlers/port_status.rs:53-59).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
