# NKA-CLOSED-2026-163: The in-kernel ramfs atomic_exchange deletes the first file when the second path is missing

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | in-kernel ramfs |
| Location | kernel:src/fs/ramfs/filesystem/atomic.rs:55-62 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

atomic_exchange removes the first path from the map before it checks that the second exists, so when the second is missing the function returns an error after the first file has been dropped and its data zeroed.

## Why it is not a finding

The observation is true at the commit: file1 is removed at kernel:src/fs/ramfs/filesystem/atomic.rs:59 and the second removal at :60 returns early on NotFound, so file1 is dropped and its data is cleared on drop (kernel:src/fs/ramfs/types.rs:66-78). It has no security effect at this commit because atomic_exchange has no caller in the source and is not re-exported through fs::ops. If wired, the result would be data loss for a caller who can already name the first path, not a privilege or disclosure issue. It is a logic bug worth fixing by checking both paths exist before removing either.

## Routes tried

1. Confirmed the order of the two removals by reading.
2. Searched the whole tree for callers of atomic_exchange: none.
3. Checked that path validation or lock ordering does not prevent the early return: they do not.
4. Checked for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
