# NKA-CLOSED-2026-250: Ramfs capsule applies no caller check, so any capsule with the IPC capability can act on any path in it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Ram file system capsule |
| Location | kernel:userland/capsule_ramfs/src/server/dispatch.rs:25-39 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The ram file system service checks no caller itself, so a capsule holding the IPC capability could send open, create and truncate requests straight to it and affect files, or inject forged replies into the kernel's reads.

## Why it is not a finding

The code facts are true at the commit: dispatch matches on the operation only (dispatch.rs:25-39), open takes any path and can create or truncate it (kernel:userland/capsule_ramfs/src/server/handlers/open.rs:28-57), and the kernel send gates admit any holder of the IPC capability (kernel:src/syscall/microkernel/ipc/send_address.rs:53-55, kernel:src/services/registry/peers.rs:27-31). But there is no victim. The only client of this service is the kernel file-descriptor layer (kernel:src/fs/fd/table/open.rs:49-53), and nothing outside src/fs calls that layer, apart from one allocation with a null path (kernel:src/fs/api.rs:38). So no other process owns a file in it, and the kernel never has a request in flight that a forged reply could answer. A direct sender can only affect files made by direct senders. This would need a fresh rating if the file layer is ever wired to a system call. Defence in depth worth doing: hold the endpoint to the kernel and refuse any sender other than the kernel.

## Routes tried

1. Read every kernel send gate for this service and found none that stops a holder of the IPC capability. This route does not stop the claim.
2. Read the in-capsule checks. Handle use is tied to the sender, but paths are open to anyone.
3. Searched for any caller of the file-descriptor layer outside src/fs and found none. This is the route that removes the victim.
4. Examined the forged-reply variant. The kernel takes the first reply whose request number matches (kernel:src/services/lifecycle/transport.rs:179-187), but with no kernel request in flight there is nothing to answer.
5. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
