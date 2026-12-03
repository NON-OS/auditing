# NKA-CLOSED-2026-072: USB audio driver: stream and PCM requests are reachable only by the audio server

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | USB audio driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_usb_audio/src/serve/one.rs:34-46, kernel:userland/capsule_driver_usb_audio/src/serve/answer.rs:36-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the usb_audio driver acts on every message except those from sender 0 or itself, so any capsule that can message it could stop the stream or queue PCM data.

## Why it is not a finding

The kernel holds driver.usb_audio0 to audio.server (kernel:src/services/registry/held_table.rs:51), callers_of returns that list (kernel:src/services/registry/held.rs:53-59) and endpoint_admits requires the caller to own it (kernel:src/services/registry/held_gate.rs:31-40). The driver's own filter drops only senders 0 and itself (kernel:userland/capsule_driver_usb_audio/src/serve/one.rs:41), so the driver depends on the kernel list alone, and the one permitted sender is the intended client.

## Routes tried

1. Sent by name from a holder of the IPC right: refused at caller_may_reach (kernel:src/services/registry/peers_check.rs:54-63).
2. Sent by service port number: it resolves to the same name and the same gate (kernel:src/syscall/microkernel/ipc/send_redirect.rs:50-56).
3. Sent by process id: refused by caller_satisfies_inbox (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:48, kernel:src/syscall/microkernel/ipc/send_caps_inbox.rs:25-38).
4. Forged a reply into the capsule: a reply is delivered only when a pending call authorises it (kernel:src/syscall/microkernel/ipc/reply.rs:45-47).
5. Redirected to the reply port: it reaches only a caller that called the sender, not this service inbox (kernel:src/syscall/microkernel/ipc/send_redirect.rs:36-45).
6. Not checked: whether audio.server relays arbitrary client bytes as stream stop to this driver. That would be a question about audio.server.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
