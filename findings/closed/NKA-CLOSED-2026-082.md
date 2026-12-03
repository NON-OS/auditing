# NKA-CLOSED-2026-082: Installer receive loop sends no reply for a receive of zero or fewer bytes, but no zero-length message can be enqueued

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_installer server loop, kernel IPC send paths |
| Location | kernel:userland/capsule_installer/src/server/runner.rs:29-44; kernel:src/syscall/microkernel/ipc/send.rs:44-46; kernel:src/syscall/microkernel/ipc/recv_from_drain.rs:33-42 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the installer loop skips a message without replying when the receive returns n of zero or less, so a zero-length call could leave its sender waiting or shift the pairing of later replies.

## Why it is not a finding

No user-space send path can put a zero-length message into an inbox. By name and port, MkIpcSend and MkIpcCall refuse length 0 with EINVAL (kernel:src/syscall/microkernel/ipc/send.rs:44-46), and a failed call removes the pending entry it pushed (kernel:src/syscall/microkernel/ipc/call/sys_ipc_call.rs:57-64). The pid route and MkIpcReply refuse it too (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:32-34, kernel:src/syscall/microkernel/ipc/reply.rs:29-34), and so does the stdin write (kernel:src/syscall/microkernel/proc_stdin.rs:33-35,56). A receive returns n <= 0 without taking a message for EAGAIN and ETIMEDOUT (kernel:src/syscall/microkernel/ipc/recv_from_drain.rs:33-42), so no reply is owed. After a message is taken, a non-positive return is only EFAULT from the receiver's own buffer (kernel:src/syscall/microkernel/ipc/recv_from_deliver.rs:42-60), which a sender cannot cause. Replies are paired with entries marked served at dequeue and not with a blind queue position (kernel:src/syscall/microkernel/ipc/recv_from_drain.rs:34, kernel:src/syscall/microkernel/ipc/pending_reply/reply_rule.rs:31-42).

## Routes tried

1. Zero-length MkIpcCall to the installer: refused at kernel:src/syscall/microkernel/ipc/send.rs:44, pending entry removed.
2. Zero-length MkIpcSendToPid to the installer pid: refused at kernel:src/syscall/microkernel/ipc/send_to_pid.rs:32.
3. Kernel-originated messages: kernel-built payloads with correlation 0 and no pending reply entry, so skipping one owes no reply; not every such sender was read for a possibly empty payload.
4. Reply pairing shift from a skipped non-call message: replies are matched to entries marked served, so it cannot shift pairing.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
