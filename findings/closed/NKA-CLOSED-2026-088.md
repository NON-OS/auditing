# NKA-CLOSED-2026-088: The anonymous-network capsule's reply slice cannot panic, because the IPC call never returns more than the buffer it was given

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | anonymous-network capsule TCP client |
| Location | kernel:userland/capsule_net_anon/src/tcp_client/envelope.rs:34-39 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the anonymous-network capsule's TCP client slices the reply buffer by the raw return value of the IPC call with only a negative check, so a return value larger than the buffer would panic the capsule.

## Why it is not a finding

The kernel never returns a length above the caller's buffer. The reply copy length is the smaller of the message length and the caller's length, and that copy length is the value returned (kernel:src/syscall/microkernel/ipc/recv_reply.rs:48-53). The call handler returns only that receive result or a negative error (kernel:src/syscall/microkernel/ipc/call/sys_ipc_call.rs:38-43,52-53,56-65,70-74). An oversize reply is truncated, not reported by its full length, so the slice at kernel:userland/capsule_net_anon/src/tcp_client/envelope.rs:34-39 stays in bounds. The parser afterwards checks the header and payload lengths (kernel:userland/capsule_net_anon/src/tcp_client/envelope.rs:51-70).

## Routes tried

1. Looked for a kernel path that returns the full message length on truncation: none, the copy length uses a minimum (kernel:src/syscall/microkernel/ipc/recv_reply.rs:49).
2. Looked for a positive return from a path other than the receive, such as the send result or the timeout retry: the send result is returned only when negative, and the retry calls the same function (kernel:src/syscall/microkernel/ipc/call/given_up.rs:36-46).
3. Looked for a second implementation of the call syscall reached through the router (kernel:src/syscall/dispatch/router/microkernel_ops/ops1.rs:27): it reaches the same handler (kernel:src/syscall/microkernel/dispatch/ipc.rs:31). The libc wrapper passes the buffer length unchanged (kernel:userland/libc/src/ipc/call.rs:20-27).
4. Checked the published findings and closed cases for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- A sibling client in the network core capsule checks the return value against its buffer; the missing check here is a hardening note, not a defect at this commit.
