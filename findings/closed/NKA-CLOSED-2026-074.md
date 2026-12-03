# NKA-CLOSED-2026-074: USB mass storage server slices its receive buffer by the returned length, which the kernel never lets exceed the buffer

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_usb_msc server loop |
| Location | kernel:userland/capsule_driver_usb_msc/src/server/runner.rs:41-43; kernel:userland/libc/src/ipc/recv_from.rs:26-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the server loop slices rx[..n] with the length returned by the receive call and, unlike another driver, does not clamp it to the buffer, so an oversized message could panic the capsule.

## Why it is not a finding

The kernel receive returns the number of bytes copied, which is the smaller of the message length and the buffer length (kernel:src/syscall/microkernel/ipc/recv_from_deliver.rs:42,62), and every other return is zero or negative (kernel:src/syscall/microkernel/ipc/recv_from_drain.rs:39-40, kernel:src/syscall/microkernel/ipc/recv_from.rs:36-48). The capsule passes its buffer length (kernel:userland/capsule_driver_usb_msc/src/server/runner.rs:41) and filters n <= 0 before slicing (kernel:userland/capsule_driver_usb_msc/src/server/runner.rs:42-43), so the slice cannot panic. The driver is also held to the kernel only, so no capsule can send to it (kernel:src/services/registry/held_table.rs:39, kernel:src/services/registry/held_lists.rs:28). A clamp like the other driver's would be consistency only.

## Routes tried

1. Oversized message up to 1 MiB into a smaller buffer: truncated to the buffer length, which is returned (kernel:src/syscall/microkernel/ipc/send.rs:44, kernel:src/syscall/microkernel/ipc/recv_from_deliver.rs:42).
2. Any sender reaching inbox 0 by name or pid: refused for every capsule by the kernel-only hold (kernel:src/services/registry/peers_check.rs:54-63, kernel:src/services/registry/peers_inbox.rs:29-34).
3. A negative length reaching the slice as a huge usize: filtered by the n > 0 test (kernel:userland/capsule_driver_usb_msc/src/server/runner.rs:42).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
