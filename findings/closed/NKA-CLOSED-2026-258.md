# NKA-CLOSED-2026-258: The virtual file system has no per-owner access control between capsules that hold the FileSystem capability, which the project documents

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_vfs (file store server) |
| Location | kernel:userland/capsule_vfs/src/server/handlers/unlink.rs:44-53; kernel:userland/capsule_vfs/src/server/handlers/truncate.rs:50-59; kernel:userland/capsule_vfs/src/server/handlers/chmod.rs:46-52; kernel:userland/capsule_vfs/src/server/handlers/rename.rs:56-65 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that unlink, truncate, chmod, rmdir and rename in the file store server never compare the file's recorded owner with the caller, so any capsule holding the FileSystem capability can delete, truncate, make read-only or rename another capsule's files.

## Why it is not a finding

The observation is true at the commit: the handlers check only the read-only /capsules rule and, for unlink, truncate and rename, whether another process holds the file open under /linux-packs, and none compares the owner (kernel:userland/capsule_vfs/src/server/handlers/unlink.rs:44-53). It is not a new finding because the project's threat model already states the model: a capsule with FileSystem can open any file in the store, another capsule's included, because open checks the file's mode and not who made it (kernel:docs/overview/threat-model-assets.md:31-34). Open with truncate already destroys contents for any such caller (kernel:userland/capsule_vfs/src/server/handlers/open.rs:55-73), so removing files or changing their mode adds nothing beyond the documented reach. Only capsules that already hold FileSystem can reach it. The specific assets where this design matters are covered by separate published findings (for example NKA-2026-003). The missing owner check is a design limit worth fixing with per-path owner rules or guarded trees for sensitive records.

## Routes tried

1. Looked for an owner comparison in the mutating handlers or in the store layer: none found, so the code description holds.
2. Checked whether the model is documented: yes, in the threat model assets page at the lines cited, which settles the verdict.
3. Looked for a per-capsule namespace or path prefix in the gate and handlers: none found.
4. Checked for duplicates: the same root cause underlies NKA-2026-003, which is a separate, specific effect and not this general observation.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
