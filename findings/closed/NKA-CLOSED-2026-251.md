# NKA-CLOSED-2026-251: Ramfs memory limits do not count path strings, so its heap can be exhausted

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Ram file system capsule |
| Location | kernel:userland/capsule_ramfs/src/store/state.rs:34-44 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The store limits count file bytes and file count but not the path strings kept for each file and each open handle, so one sender can use up the capsule's 16 MiB heap and make it stop.

## Why it is not a finding

The arithmetic holds at the commit. A path can be about 8 KiB because no path length cap exists (kernel:userland/capsule_ramfs/src/server/handlers/open.rs:28-46, kernel:userland/capsule_ramfs/src/server/runner.rs:27-36), each file key and each handle keeps its own copy (state.rs:34-44, kernel:userland/capsule_ramfs/src/handles.rs:20-50), and the byte limit counts file data only (kernel:userland/capsule_ramfs/src/store/limits.rs:30-38), so the total can pass the 16 MiB heap (kernel:userland/libc/src/heap/init.rs:24). A sender needs only the IPC capability. The effect is that the ram file system capsule stops, and it has no reachable client at this commit, as in the related caller-check note: nothing outside src/fs reaches its only client (kernel:src/fs/fd/table/open.rs:49-53). So stopping it denies service to nobody else. It would need a fresh rating if the file layer is wired to a system call. A robustness note worth fixing: cap the path length and charge path strings against a byte budget.

## Routes tried

1. Looked for a path length cap. None, so the claim holds.
2. Redid the memory arithmetic from the limits and found a worst case above the heap size.
3. Checked the reaper. It closes handles of dead owners but files stay.
4. Searched for any other user of the service whose access could be denied. None found.
5. Did not check what the libc allocation-failure path does or whether the capsule is restarted. Neither changes the verdict at this commit.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
