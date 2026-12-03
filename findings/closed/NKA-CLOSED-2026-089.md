# NKA-CLOSED-2026-089: A malformed frame sent to the settlement service cannot release another capsule's waiting call, because replies are paired by correlation token

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | settlement capsule server loop and kernel IPC reply pairing |
| Location | kernel:src/syscall/microkernel/ipc/pending_reply/pop.rs:29-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the settlement service answers an unparseable frame from any sender onto a shared reply endpoint, and that this reply would release a different capsule that is blocked waiting for a real answer, making that call fail.

## Why it is not a finding

The settlement service does send an error reply to the shared endpoint after an unparseable frame (kernel:userland/capsule_nox_settle/src/server/runner.rs:61,65), but the kernel does not hand that reply to whichever capsule is waiting. A send to a capsule's own reply inbox is paired with the pending request the server dequeued last, by correlation token (kernel:src/syscall/microkernel/ipc/send_redirect.rs:36-43; kernel:src/syscall/microkernel/ipc/pending_reply/pop.rs:29-38). A plain send carries correlation 0 (kernel:src/syscall/microkernel/ipc/send.rs:29-30), so when the server dequeues the malformed frame, nothing is paired and the reply goes to the server's own inbox. A waiting caller accepts only a message whose correlation equals its own non-zero token (kernel:src/syscall/microkernel/ipc/recv_reply.rs:48), and other messages are dropped.

## Routes tried

1. Sent a plain malformed frame (read as a route): the redirect finds no pending entry because the last-served token is 0 (kernel:src/syscall/microkernel/ipc/pending_reply/mark.rs:30-36; kernel:src/syscall/microkernel/ipc/pending_reply/served_rule.rs:45-53), so the error reply never reaches another capsule.
2. Sent the malformed frame with an IPC call instead: the error reply returns to the attacker's own pending entry (kernel:src/syscall/microkernel/ipc/send_reply.rs:31-71).
3. Forged a reply directly into the waiting capsule's inbox: its correlation is 0, so it is dropped (kernel:src/syscall/microkernel/ipc/recv_reply.rs:21-55).
4. Looked for an interleaving between the waiting capsule's request being dequeued and answered: the server handles one request per loop iteration (kernel:userland/capsule_nox_settle/src/server/runner.rs:37-66).
5. Noted but did not settle: the last-served table has 1024 slots indexed by process id modulo 1024 (kernel:src/syscall/microkernel/ipc/pending_reply/state.rs:41-54), so servers whose ids collide could overwrite each other's slot. That is a separate kernel question and needs a run with more than 1024 processes.
6. Checked the published findings and closed cases for a duplicate: none by content.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- Did not run two callers against the settlement service.
