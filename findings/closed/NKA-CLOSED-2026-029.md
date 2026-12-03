# NKA-CLOSED-2026-029: The capsule reply inbox is registered unowned during spawn, but sends to it are refused until it is adopted

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | IPC endpoint registry and capsule spawn |
| Location | kernel:src/kernel_core/process_spawn/capsule_spawn/runner/install/install.rs:42-44; kernel:src/kernel_core/process_spawn/capsule_spawn/runner/install/install.rs:97; kernel:src/syscall/microkernel/ipc/send_caps.rs:36-45 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

During a capsule spawn the reply inbox exists with owner 0 and no required capabilities until it is adopted, so another capsule might queue a message in that window that the new capsule later reads as a reply.

## Why it is not a finding

The endpoint is registered with required capabilities 0 (kernel:src/kernel_core/process_spawn/capsule_spawn/runner/install/install.rs:43-44), and kernel:src/syscall/microkernel/ipc/send_caps.rs:43-44 refuses any send to an endpoint whose requirement is 0, with a comment saying so. The sender chosen path to an endpoint, as_addressed, calls that check first, so a send by name or port in the window gets a permission error. Reply delivery needs a pending entry made by the destination own call, which the new process has not made.

## Routes tried

1. Tried a named or port send in the window: refused by the zero requirement check.
2. Tried holding the same inbox name from a second process: the registration collides and the spawn fails.
3. Tried the kernel route function: its only caller runs after the requirement check.
4. Tried the reply syscall: it needs a pending call entry from the destination, which does not exist yet.
5. Tried send to pid and the other enqueue callers: they use kernel chosen names.
6. Not traced: leftover queued content from a crash path, which would be a different claim. Nothing was built or run.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
