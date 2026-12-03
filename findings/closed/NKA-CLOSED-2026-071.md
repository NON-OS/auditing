# NKA-CLOSED-2026-071: UFS driver: the read path reaches the wedged slot check through exec and run before any command is written

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | UFS driver capsule, command slot |
| Location | kernel:userland/capsule_driver_ufs/src/ufs/disk/rw.rs:28-41, kernel:userland/capsule_driver_ufs/src/ufs/scsi/exec.rs:42-60, kernel:userland/capsule_driver_ufs/src/ufs/slot/run.rs:36-39 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the UFS read path does not check slot_held before it issues a command, unlike the write path, so a read after a request the device never completed could issue a new command on a slot the device still owns.

## Why it is not a finding

The check is made one call deeper. read() calls exec (kernel:userland/capsule_driver_ufs/src/ufs/disk/rw.rs:37), exec calls run (kernel:userland/capsule_driver_ufs/src/ufs/scsi/exec.rs:60), and run begins with `if c.slot_held(hw) { return Err(UfsError::Host) }` (kernel:userland/capsule_driver_ufs/src/ufs/slot/run.rs:37-39), before the command parts are written and before the doorbell. The latch is set by slot_held when the doorbell bit is still set (kernel:userland/capsule_driver_ufs/src/ufs/ctx.rs:45-50). The read returns the error before it reads the data region (rw.rs:37-38), so no stale data is returned.

## Routes tried

1. Looked for another path to the slot that skips run: a search for slot_held and wedged finds only rw.rs:54, run.rs:37 and run.rs:61.
2. Looked at a write before the check: exec zeroes the data region for a read (kernel:userland/capsule_driver_ufs/src/ufs/scsi/clear.rs:22-27, called at exec.rs:57-59) before run's check. On a wedged slot that is a processor write of zeros into a region the stuck device may still write to. It has no observable effect, because run then fails and every later request fails at the latch. It does contradict the latch comment (kernel:userland/capsule_driver_ufs/src/ufs/ctx.rs:32-35). Moving the check ahead of clear() would make the comment hold.
3. Looked for stale or torn data returned: data.get runs only after exec returned Ok.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
