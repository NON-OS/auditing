# NKA-CLOSED-2026-158: Handover record authenticated data is the same for every way-3 header, so an old record can be pasted back

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | encrypted volume key handover |
| Location | kernel:src/fs/blockfs_volume/handover/seal.rs:26-34, kernel:src/fs/blockfs_volume/key_wrap.rs:33-40, kernel:src/fs/blockfs_volume/handover/moved.rs:37-58 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The sealed handover record is bound only to header bytes that are constant for all way-3 headers, so a record copied from an old disk image would still unwrap after the real handover was consumed.

## Why it is not a finding

The observation is true at the commit: the record authenticated data is header bytes 0..56 plus the magic (kernel:src/fs/blockfs_volume/handover/seal.rs:29-33), and for a way-3 header those bytes are constant (kernel:src/fs/blockfs_volume/key_wrap.rs:35-40). It gives no gain beyond what the attack already needs. The party must hold a disk copy taken while a handover was pending, must write the key sector, and must boot a chain that the TPM gives the handover key; the old copy and that key already yield the volume key, which is never rotated (kernel:src/fs/blockfs_volume/handover/rewrap.rs:28-46). The window for a disk copy is documented in kernel:src/fs/blockfs_volume/handover/mod.rs:31-38. The wording that a record lasts one boot is too strong against a kept copy, and binding the record to a counter or rotating the key after a handover would close that gap.

## Routes tried

1. Checked whether anything binds the record to one handover: no nonce, counter or epoch.
2. Checked whether clearing the record stops reuse: it clears the disk, but a byte copy can be pasted back.
3. Worked out what a replay gains over the old copy: the old copy plus the handover key already gives the volume key, so nothing new.
4. Checked for a duplicate: a related earlier candidate on a failed clear was refuted on the same reasoning, and no published finding covers the handover.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
