# NKA-CLOSED-2026-073: USB microphone driver identifies its streamer by a bare pid, but a pid cannot be reused inside the one second liveness window

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_usb_mic gate |
| Location | kernel:userland/capsule_driver_usb_mic/src/gate.rs:29-70; kernel:userland/capsule_driver_usb_mic/src/run.rs:39,62-66; kernel:userland/capsule_driver_usb_mic/src/ops.rs:48-62 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the microphone driver grants read and stop to a peer by pid equality alone and checks liveness only once a second, so a new process that takes the exiting streamer's pid within that second could read captured audio without the microphone capture right.

## Why it is not a finding

The precondition cannot be met. Process ids come from one serialized counter that only moves forward and wraps only at the top of the 32-bit range, skipping pids that are alive (kernel:src/process/core/table/pid.rs:23-42, kernel:src/process/core/table/pid_alloc.rs:28-38). A freed pid comes back only after about 2^32 further allocations, and the driver reaps a dead streamer within one second (kernel:userland/capsule_driver_usb_mic/src/run.rs:62-66). The code facts in the claim are true: own() is pid equality only (kernel:userland/capsule_driver_usb_mic/src/gate.rs:54-56) and read and stop use it (kernel:userland/capsule_driver_usb_mic/src/ops.rs:52-62), while start re-checks the capture right (kernel:userland/capsule_driver_usb_mic/src/gate.rs:40-43). Optional hardening: check the right on read as well, so the gate does not rest on pid identity.

## Routes tried

1. Fast pid reuse: stopped by the monotonic counter over the 32-bit range (kernel:src/process/core/table/pid_alloc.rs:28-38); about 4.29e9 creations would be needed inside one second.
2. Forging the sender pid: the kernel stamps the sender on the envelope and the receiver parses it back, so a sender cannot supply it (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:52, kernel:src/syscall/microkernel/ipc/sender_pid.rs:21-23).
3. A thread of the streamer's own process: it shares the process capabilities, so it gains nothing (kernel:src/services/registry/peers_check.rs:23-36).
4. Reaching the driver at all: it is not on a held list, so any IPC holder can send to it; the pid match is the remaining barrier (kernel:src/services/registry/held_table.rs:30-66).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
