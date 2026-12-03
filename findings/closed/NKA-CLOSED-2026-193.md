# NKA-CLOSED-2026-193: SeqLock writer does not order its data store after the odd sequence store (duplicate of NKA-2026-038)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel sequence lock |
| Location | kernel:src/sys/sync/seqlock/write.rs:27-36; kernel:src/sys/sync/seqlock/read.rs:27-42; kernel:src/sys/sync/seqlock/state.rs:25-32 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that the sequence lock writer stores the sequence odd with Release ordering and then does a plain data store that may be reordered before it, so a reader can accept a torn value.

## Why it is not a finding

This is the same bug as NKA-2026-038 (informational). The writer does a Release store of the odd sequence, a plain write of the data, then a Release store of the even sequence, with no release fence after the first store (kernel:src/sys/sync/seqlock/write.rs:27-36), and the reader copies the data non-atomically (kernel:src/sys/sync/seqlock/read.rs:27-42). The candidate only adds that weaker hardware ordering on aarch64 could also expose it, which is another aspect of the same defect. No code outside src/sys/sync uses the type, so nobody can reach it at the commit.

## Routes tried

1. Re-read the writer and reader at the commit; the code matches the claim, with line numbers a few lines off in the candidate.
2. Searched every crate in the tree for SeqLock outside src/sys/sync; no user was found.
3. Compared with published findings by content and matched NKA-2026-038 on the same functions and the same ordering gap.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
