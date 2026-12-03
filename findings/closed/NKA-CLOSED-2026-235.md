# NKA-CLOSED-2026-235: Extended attribute table in the Linux capsule has no entry count limit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/file/xattrs/xattr_table/set.rs:29-43; kernel:userland/capsule_linux/src/linux/file/locks/lock/room.rs:17-41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The guest extended attribute store limits value and name sizes but not the number of entries, so a guest could grow the personality heap until it aborts.

## Why it is not a finding

The observation is true at the commit: a new entry is pushed with no count limit (set.rs:29-43), unlike the lock table which has an explicit cap (room.rs:17-41). It has no security effect. The table is a process static, one personality process serves one family, and a family is the guest and what it forks, so the attacker and every affected party are the same process tree. The heap is fixed at start and backed then, so system memory is not drawn on, and the end is an abort of that one process. No code acts on the stored attributes, so there is no privilege route. A cap like the lock table has, and forgetting entries when a directory is removed, are robustness fixes worth making.

## Routes tried

1. Checked the code as claimed: true, no count bound.
2. Checked who shares the table: only the guest's own family.
3. Checked the heap bound: fixed at start, so only that heap is exhausted.
4. Checked whether stored attributes are acted on, for example a capability attribute: no consumer.
5. Checked the published findings for a duplicate: none, the kernel IPC bound findings are different code.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
