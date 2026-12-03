# NKA-CLOSED-2026-162: The in-kernel ramfs truncate function allocates a caller-sized buffer with no maximum file size check

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | in-kernel ramfs |
| Location | kernel:src/fs/ramfs/filesystem/atomic.rs:134-164, kernel:src/fs/ops.rs:182-187 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

atomic_truncate resizes a file to a caller-supplied length without the 256 MiB MAX_FILE_SIZE check that create and write enforce, so a huge length would exhaust the kernel heap.

## Why it is not a finding

The observation is true at the commit: the cap is enforced in create and write (kernel:src/fs/ramfs/filesystem/ops.rs:35, kernel:src/fs/ramfs/filesystem/ops_write.rs:33) but atomic_truncate only validates the path and then resizes (kernel:src/fs/ramfs/filesystem/atomic.rs:148-150), reached through fs::ops::truncate (kernel:src/fs/ops.rs:184-186). It has no security effect at this commit because fs::truncate has no caller anywhere in the source, and the fd truncate path goes to the ramfs capsule over IPC instead. If wired, the effect would be heap exhaustion or an allocation failure abort. It is worth fixing by refusing lengths above MAX_FILE_SIZE before allocating.

## Routes tried

1. Confirmed the missing cap by reading the function.
2. Searched for callers of atomic_truncate and fs::truncate: only the one wrapper, which itself has no caller.
3. Checked that the fd truncate path uses a different backend.
4. Checked for a duplicate: a published finding on capsule load copy sizes is a different path.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
