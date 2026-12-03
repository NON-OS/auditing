# NKA-CLOSED-2026-092: The settings capsule's missing reply checks have nothing to catch, because the kernel truncates replies and delivers only the reply with the call's own token

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | settings capsule IPC clients and kernel IPC call |
| Location | kernel:src/syscall/microkernel/ipc/recv_reply.rs:48-53 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that two clients in the settings capsule accept a reply without checking that it belongs to the request, and that one slices its buffer by a returned length it never compares with the buffer size, so a forged or oversize reply could panic the capsule or be taken as applied.

## Why it is not a finding

Both halves are stopped in the kernel. The IPC call returns at most the caller's buffer length, because the copy length is the smaller of the message length and that length (kernel:src/syscall/microkernel/ipc/recv_reply.rs:48-53), so the slice at kernel:userland/capsule_settings/src/settings/ipc/call.rs:70 stays in bounds after the checks at lines 56 and 60-62. The kernel delivers to a call only a message whose correlation equals that call's own non-zero token, and drops the rest (kernel:src/syscall/microkernel/ipc/recv_reply.rs:48; kernel:src/syscall/microkernel/ipc/call/token.rs:17-18). The two names the clients talk to are system names that only the kernel spawn path can register (kernel:src/services/registry/system_names.txt:70,351).

## Routes tried

1. Asked whether the return value can exceed the buffer: the settings client passes its buffer length as the maximum (kernel:userland/capsule_settings/src/settings/ipc/call.rs:44-51), through the libc wrapper (kernel:userland/libc/src/ipc/call.rs:31-42) and the call handler (kernel:src/syscall/microkernel/dispatch/ipc.rs:31) to the correlated receive. It cannot.
2. Asked whether a stale or forged reply can be accepted: a reply to an earlier timed-out call carries the old token and is dropped (kernel:src/syscall/microkernel/ipc/call/settle.rs); a plain send carries correlation 0 (kernel:src/syscall/microkernel/ipc/send.rs:29-30).
3. Asked whether a less-trusted party can own the policy or desktop shell names: runtime registration is refused unless the caller is from the system tier, holds the register right and names a runtime-registrable network name (kernel:src/syscall/microkernel/ipc/register_allowed.rs; kernel:src/services/registry/reserved.rs).
4. Read the shell client's own reads: it reads the status word only after enough bytes arrived and copies only after the full length arrived (kernel:userland/capsule_settings/src/settings/access/shell.rs:58-66). No out-of-bounds read.
5. Checked the published findings and closed cases for a duplicate: none.
6. Residual, not scored: the client does not compare the reply's operation or field with the request, and does not check the shell reply version. These checks would matter only if the kernel's correlation were removed.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
