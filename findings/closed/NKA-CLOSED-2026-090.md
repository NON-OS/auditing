# NKA-CLOSED-2026-090: The payment meter does not create a new key before the virtual file system has adopted its disk store, because the persistence answer waits for the load

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | payment capsule key restore, policy restore and virtual file system store loading |
| Location | kernel:userland/capsule_policy/src/restore/awaits.rs:33-35 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the payment meter makes a new secp256k1 key when its key file reads as absent, without checking that the virtual file system has finished loading its store, so a boot-order race could replace a sealed key that exists on disk.

## Why it is not a finding

The meter creates a new key only when the policy service answers that persistence is on (kernel:userland/capsule_payment/src/disk/file.rs:49-51); any other answer gives a refusal and no new key (kernel:userland/capsule_payment/src/keys/secp.rs:46; kernel:userland/capsule_payment/src/meter/hold.rs:53-55). The policy service holds that answer until its restore has finished (kernel:userland/capsule_policy/src/restore/awaits.rs:33-35), and the restore first waits for the virtual file system to report its store loaded (kernel:userland/capsule_policy/src/restore/stage.rs:23-61). The virtual file system makes all disk records visible at once, adopting the staged set only at the last step before it reports settled (kernel:userland/capsule_vfs/src/server/seeder_step.rs:40-51; kernel:userland/capsule_vfs/src/store/fdtable/packages.rs:41-50). So when persistence reads as on, a key file that is on disk is already visible and the open does not report absent.

## Routes tried

1. Looked for the policy default leaking as persistence on before restore: the awaits check holds the answer while restore is unsettled.
2. Looked for the key file becoming visible in part during staging: the staged set is adopted in one step.
3. Looked at a late disk: the virtual file system settles with no disk after a wait (kernel:userland/capsule_vfs/src/server/seeder_step.rs:61-79), restore then finishes with persistence not set (kernel:userland/capsule_policy/src/restore/stage.rs:55-58), and the meter gets the refusal. A person turning persistence on in the same boot could reach the absent path (kernel:userland/capsule_policy/src/store/set_bool.rs:45), but the save then needs the disk and fails (kernel:userland/capsule_payment/src/disk/file.rs:58-68). Staging skips a name already in memory (kernel:userland/capsule_vfs/src/store/fdtable/packages.rs:53); this was not traced further and needs a booted run with a late store disk.
4. Looked at deleting the key file offline (a hostile storage holder): the deletion already destroys the sealed key, so a new address adds no further loss. Informational.
5. Residual route outside the claim, not settled: a holder of the file-system capability can unlink the key file in memory with no owner check (kernel:userland/capsule_vfs/src/server/handlers/unlink.rs:44-50); if the meter then reopens its key in the same boot, which happens only after a restart of the payment capsule (kernel:userland/capsule_payment/src/meter/hold.rs:56-58), it would see absent and write a new key over the disk record (kernel:userland/capsule_vfs/src/blk/store_replace.rs:59-72). It shares its root with the already published finding on missing per-owner checks in the virtual file system and needs a running test.
6. Checked the published findings and closed cases for a duplicate of the claim itself: none.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- Did not boot with a disk image holding a key file, and did not test the restart route.
