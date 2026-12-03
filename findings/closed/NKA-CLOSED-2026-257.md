# NKA-CLOSED-2026-257: Package store loader accepts a payload whose table digest field is all zero

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | File service capsule, package store loader |
| Location | kernel:userland/capsule_vfs/src/blk/store.rs:61-64 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The loader skips hashing when the stored digest is sixteen zero bytes, so someone who rewrites the store could serve a changed payload without a digest check.

## Why it is not a finding

True at the commit: verify returns Ok for an all-zero digest (store.rs:61-64), and the format documents zero as none (kernel:userland/nonos_disk_map/src/container.rs:23). It gives nothing to an attacker. The digest is an unkeyed 16-byte digest kept in the same unencrypted table it protects (store.rs:65, container.rs:19-24), so anyone who can write the payload can write the table and recompute it. It detects bit-rot only, with or without the zero case. Authenticity is checked downstream where it matters: capsule images from the package store are refused by the kernel signature gate, not by the store digest (kernel:userland/capsule_installer/src/server/handlers/load_by_name/artifacts.rs:37-47, kernel:src/kernel_core/process_spawn/capsule_spawn/from_vfs/load/spawn.rs:33-73), and sealed records are authenticated by their own seal. Plain kept files have no authenticity against someone who writes the disk offline, which the project documents (kernel:docs/overview/threat-model-a-hostile-or.md:47-51). It is a clarity note: say in the format document that the digest is integrity only, and reject zero digests for non-streamed entries.

## Routes tried

1. Checked the capsule image path. The kernel signature gate refuses a replaced image, which stops the main effect.
2. Checked streamed wallpapers. They are held to a pinned hash in a signed catalog, not traced into the catalog code.
3. Checked packed Linux programs. They are hashed, but the comparison against a signed pin was not traced line by line.
4. Checked sealed records. Their own seal authenticates them.
5. Considered plain kept files. They have no authenticity against offline writers, a documented property of the unencrypted store that does not depend on the zero case.
6. Checked the list of published findings. A related item about another component's digests is a different bug.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
