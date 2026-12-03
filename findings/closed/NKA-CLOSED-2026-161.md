# NKA-CLOSED-2026-161: The file descriptor table is one global table with no owner, so capsules would share descriptors if the layer were connected

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel file descriptor layer |
| Location | kernel:src/fs/fd/table/core.rs:24-28, kernel:src/fs/fd/types.rs:53-62, kernel:src/fs/fd/table/cloexec.rs:22-34 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

FD_TABLE is a single global map and OpenFile has no owner field, so any caller could use or close any descriptor, and fd_close_cloexec would close every close-on-exec descriptor of every process.

## Why it is not a finding

The observation is true at the commit: the table is one static map (kernel:src/fs/fd/table/core.rs:26-27), OpenFile has no pid or owner (kernel:src/fs/fd/types.rs:54-62), and fd_close_cloexec removes every close-on-exec entry (kernel:src/fs/fd/table/cloexec.rs:23-33). It has no security effect at this commit because nothing outside src/fs reaches the fd layer, and the per-process descriptor table the process layer uses is a separate structure that does not touch this one. It is a design note to address, by keying the table by capsule or removing the layer, before any syscall is routed to it.

## Routes tried

1. Looked for a per-process key or owner check in the table and its entries: none.
2. Searched for any caller outside src/fs: none.
3. Checked that the process layer uses a different per-process table.
4. Checked for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
