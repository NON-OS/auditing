# NKA-CLOSED-2026-160: The file descriptor and path layers read user pointers directly instead of through the usercopy helpers

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel file descriptor and path layers |
| Location | kernel:src/fs/fd/types.rs:143-152, kernel:src/fs/fd/types.rs:166-188, kernel:src/fs/path/cstr.rs:30-36, kernel:src/fs/fd/syscalls/stdio.rs:25-40 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Several fd and path helpers dereference a caller supplied address with only a null check, unlike their siblings that use the usercopy helpers, so a kernel or unmapped address would be read or written in kernel mode.

## Why it is not a finding

The observation is true at the commit: read_user_byte, the C string readers and write_stdout dereference the pointer after a null check only (kernel:src/fs/fd/types.rs:145-152, kernel:src/fs/fd/types.rs:172-177, kernel:src/fs/path/cstr.rs:33-34, kernel:src/fs/fd/syscalls/stdio.rs:27-28). It has no security effect at this commit because no syscall, message handler or device path outside src/fs calls them, and read_user_byte, write_user_byte and the bounded path reader have no caller at all. The fd layer is not reachable from a capsule. It is worth fixing by routing every user pointer read through usercopy or removing the unused layer.

## Routes tried

1. Confirmed the direct dereferences by reading each function.
2. Listed in-module callers: some fd helpers use the C string reader, others have none.
3. Searched the whole source outside src/fs for any reference to these entry points and for exported symbols in src/fs: none.
4. Checked for a duplicate: none among published or private findings.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
