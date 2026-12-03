# NKA-CLOSED-2026-164: The path join helper checks a string prefix with no separator boundary, but nothing calls it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | filesystem path helpers |
| Location | kernel:src/fs/path/join.rs:59-67; kernel:src/fs/path/normalize.rs:75-86 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that the path helper join_secure, and normalize_path_secure, test containment with a plain string prefix. A sibling directory whose name extends the root's last name, for example /a/bc under root /a/b, would pass.

## Why it is not a finding

The observation is true at the commit: the prefix test has no separator boundary, and normalize_path_secure does no check at all for relative paths. It has no security effect because nothing calls either helper. join_secure appears only in its definition and the re-export at kernel:src/fs/mod.rs:73, and normalize_path_secure only in its definition. No syscall, capsule, device or network input reaches them, and no exported symbol exists in src/fs. The in-kernel ramfs does its own check and rejects any .. substring (kernel:src/fs/ramfs/filesystem/path.rs:35-37). If a future caller used these helpers as a jail check, the escape would be limited to a sibling name sharing the prefix. This is worth fixing as a robustness note: require the root followed by a separator, or delete the unused helpers.

## Routes tried

1. Searched all callers of join_secure and normalize_path_secure: only the definition and the re-export at kernel:src/fs/mod.rs:73.
2. Read the ramfs path validation: it rejects .. itself and does not use these helpers (kernel:src/fs/ramfs/filesystem/path.rs:35-37).
3. Searched the tree outside src/fs for the file syscall entry points and the fs path modules: no users, and no exported symbol in src/fs.
4. Compared with the published findings list: the vfs capsule items are a different component, so this is not a duplicate.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
