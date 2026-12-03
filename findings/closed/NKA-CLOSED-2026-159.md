# NKA-CLOSED-2026-159: The file descriptor layer allocates and resizes before size caps and negates the minimum 64-bit integer in lseek

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel file descriptor layer |
| Location | kernel:src/fs/fd/syscalls/write.rs:54-55, kernel:src/fs/fd/syscalls/write.rs:65-72, kernel:src/fs/fd/syscalls/write.rs:146-162, kernel:src/fs/fd/syscalls/seek.rs:38-60, kernel:src/fs/fd/table/truncate.rs:42-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The fd write, truncate and seek functions allocate or resize buffers from caller-controlled counts and offsets before checking the maximum file size, and lseek negates a signed offset that can overflow and abort.

## Why it is not a finding

The observation is true at the commit: the buffers are sized from count before the copy cap (kernel:src/fs/fd/syscalls/write.rs:54-55, 146-147), the resize to the offset comes before the size check (kernel:src/fs/fd/syscalls/write.rs:65-72, 153-162), truncate has no cap (kernel:src/fs/fd/table/truncate.rs:44), and seek negates the offset (kernel:src/fs/fd/syscalls/seek.rs:48,60), which aborts with overflow checks on (kernel:Cargo.toml:1641). It has no security effect at this commit because no syscall, capsule or other code outside src/fs calls the fd layer; the only users are pread and pwrite in kernel:src/fs/api.rs:41-55, which also have no outside caller. If a caller were added the effect would be a kernel abort (denial of service), not memory corruption. It is worth fixing by checking sizes first and using a checked negation, or by removing the unused layer.

## Routes tried

1. Confirmed each ordering and overflow by reading.
2. Searched for callers of the fd functions and their re-exports outside src/fs: none.
3. Checked the syscall layer by name for lseek and ftruncate routing into this layer: none.
4. Checked for a duplicate: a published finding on a capsule load copy is a different, reachable path.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
