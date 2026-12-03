# NKA-CLOSED-2026-181: Exit-status and retained-output tables evict the lowest pid, not the oldest entry (duplicate of NKA-2026-047)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel process exit bookkeeping |
| Location | kernel:src/process/exit/reap_log.rs:24-39; kernel:src/process/exit/postmortem.rs:28-44; kernel:src/process/exit/teardown.rs:57-68 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that the 64-entry reap log and the 64-entry post-mortem output table both evict the numerically smallest pid while their comments speak of the oldest entry, so later exits can push out a parent unread exit status or captured output.

## Why it is not a finding

This is the same bug as NKA-2026-047 (informational). The reap log half is identical: record removes the first key of the BTreeMap, the lowest pid, once 64 entries exist (kernel:src/process/exit/reap_log.rs:24-39), and wait then returns ERRNO_CHILD (kernel:src/syscall/microkernel/wait.rs:31-44). The post-mortem output table is the same pattern in a second table (kernel:src/process/exit/postmortem.rs:28-44) and has the same class of effect, with the parent getting an error from the output call once the entry is gone (kernel:src/syscall/microkernel/proc_output.rs:56-58). Only whole-process exits reach that table, since threads are excluded (kernel:src/process/exit/teardown.rs:63-68). The effect is loss of a status or output record and nothing else. It is a robustness note worth fixing by evicting in insertion order or keeping the record per parent.

## Routes tried

1. Re-read both eviction sites at the commit and confirmed both remove the smallest pid.
2. Checked that threads do not fill the post-mortem table (teardown.rs:63-68), which narrows that half.
3. Traced the readers of both tables and found no other copy of the data.
4. Checked for pid reuse confusion; stale rows are purged when a pid is reused, so no read through a reused pid was found.
5. Compared with published findings by content and matched NKA-2026-047 on the reap log half.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
