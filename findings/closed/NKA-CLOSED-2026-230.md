# NKA-CLOSED-2026-230: Linux personality name table and nice table are never pruned

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/call/glibc.rs:36-49; kernel:userland/capsule_linux/src/linux/call/process/ids/nice.rs:60-67 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The Linux personality keeps a process wide table of thread names and a table of process priorities, adds an entry for each thread or process that sets one, and never removes entries. The candidate suspected a guest could grow the heap until the personality aborts.

## Why it is not a finding

The observation is true at the commit: names are inserted on set name with no removal (glibc.rs:36-49) and the priority list is a vector with retain then push (nice.rs:62-66). It has no security effect. One personality process serves one family of guest processes, so the abort that follows heap exhaustion ends only the family of the guest that caused it. Every process in a family runs as root inside the guest (kernel:userland/capsule_linux/src/linux/call/process/ids/who.rs:41-42), so the guest can already end its own family by ordinary means. Other families, other capsules and the kernel are not reached. Growth is slow because ids run through the 32 bit range before wrapping (kernel:src/process/core/table/pid_alloc.rs:28-38) and the heap is fixed. Removing the entries when a task or process is forgotten is a robustness fix worth making.

## Routes tried

1. Looked for cleanup of either table on thread or process exit: none found.
2. Checked whether process id reuse bounds growth: it does not, ids run through the full 32 bit range.
3. Checked the task cap: it bounds live tasks only.
4. Checked who is harmed: only the guest's own family, which it can already kill.
5. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
