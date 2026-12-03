# NKA-CLOSED-2026-262: Boot media identification answers 'not boot media' on any read or parse failure, which is a usability safeguard and not a security boundary

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_disk boot_media (installer disk filtering) |
| Location | kernel:userland/nonos_disk/src/boot_media/read.rs:26-34; kernel:userland/nonos_disk/src/boot_media/volumes.rs:38-46; kernel:userland/nonos_disk/src/boot_media/identify.rs:40-49; kernel:userland/nonos_disk/src/boot_media/fat_chain.rs:31-43 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that every failure to read or parse a disk's partition data makes the boot-media test return false, so the boot medium could be offered as an install target, for example in the fallback path when a crafted partition table hides the boot volume.

## Why it is not a finding

The code facts are true at the commit. The sector reader returns nothing on a count above 256, a capacity error or a read error (kernel:userland/nonos_disk/src/boot_media/read.rs:26-34). In the fallback path the volume scan reads count times entry size in one call, so an entry size of 4096 with 65 or more entries exceeds 256 sectors and no volume is listed (kernel:userland/nonos_disk/src/boot_media/volumes.rs:38-46). Failures therefore fail open, in that the disk is not marked as boot media. There is no security effect: the party who can alter the boot medium's partition table already has write access to that medium and can erase it directly, and being offered as a target is not an install, because the user still chooses the disk. The harm would land only on the medium the user booted from. The path with a loader record does not read the whole array that way. It is a robustness note worth fixing: treat 'could not read or parse' as unknown and withhold the disk, and read the table array in bounded chunks.

## Routes tried

1. Checked the caller layer: the disk scan drops a disk only for a partition match, lists loader matches as withheld, and also withholds the disk the kernel block layer runs from, but that last check does not cover USB devices.
2. Checked whether the loader record is always present: not traced, since the loader is not in this tree; the hiding applies only in the fallback.
3. Checked the adversary: changing the stick's table needs write access to the stick, which gives no new capability.
4. Checked the bad-cluster marker accepted as a chain link: the walk is bounded at 64 clusters, so it only ends in a failed read, with no loop.
5. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
