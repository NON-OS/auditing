# NKA-CLOSED-2026-248: nsh.attest regenerates host keys when the stored key file is replaced (same root cause as NKA-2026-003)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nsh attest key store |
| Location | kernel:userland/capsule_nsh_attest/src/keys/mod.rs:119-163; kernel:userland/capsule_nsh_attest/src/keys/seal.rs:71-84; kernel:userland/capsule_nsh_attest/src/store.rs:94-100 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that nsh.attest treats a stored key file of the wrong length or one that fails authentication as keys from another boot state and replaces it with new host keys, so anyone who can overwrite the file forces a re-key and remote logins are refused until re-enrolment.

## Why it is not a finding

The root cause is NKA-2026-003: the /nonos/nsh directory is in the shared file store and the file service guards only /linux-home and /linux-private (kernel:userland/capsule_vfs/src/server/fs_gate/guard.rs:28-32), so any FileSystem holder can replace files there. The re-key behaviour is intended design: a file that does not open under the machine key is set aside and new keys are made (kernel:userland/capsule_nsh_attest/src/keys/mod.rs:119-163). The attacker cannot supply keys, because the file must open under the machine key (kernel:userland/capsule_nsh_attest/src/keys/seal.rs:71-84), so the effect is only a denial of remote login until the operator enrols again. The role table and anchor in the same directory, covered by NKA-2026-003, are the larger effect. The claim that a crash between unlink and write loses the file did not hold, since the file service unlink acts on the in-memory table and the disk record stays until the replacement is persisted.

## Routes tried

1. Checked whether the file service guards /nonos/nsh; it does not.
2. Checked for an owner check on unlink or overwrite; there is none, and recreating the file makes the caller the owner.
3. Checked whether the attacker can inject keys; vault authentication under the machine key stops that.
4. Checked the crash-loss sub-claim; the disk record is replaced in one sector write, so it did not hold.
5. Checked that tampering takes effect only at the next boot, since load runs only while no keys are held.
6. Compared with published findings by content and matched NKA-2026-003 on the missing guard.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
