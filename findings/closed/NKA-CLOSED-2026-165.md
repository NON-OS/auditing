# NKA-CLOSED-2026-165: Pipe splice and vmsplice helpers allocate by caller length with no cap, but no syscall reaches them

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | fs/pipe splice support (src/fs/pipe/splice_support.rs) |
| Location | kernel:src/fs/pipe/splice_support.rs:34; kernel:src/fs/pipe/splice_support.rs:93-95; kernel:src/fs/pipe/splice_support.rs:111-112 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The pipe splice and vmsplice helpers allocate a buffer of the caller supplied length, and the iov count is unbounded, so a wired call could request a huge kernel allocation.

## Why it is not a finding

True and without a security effect at this commit. pipe_splice_read allocates vec![0u8; len] before any check (kernel:src/fs/pipe/splice_support.rs:34), and pipe_vmsplice_to and pipe_vmsplice_from do the same per iov entry with no cap on length or entry count (splice_support.rs:93-95,111-112). pipe_tee is bounded by the source pipe content and is not part of it. But a search for splice, vmsplice and tee over src finds only the module declaration and the re-export in kernel:src/fs/pipe/mod.rs:20,27. No syscall handler, file system operation or capsule call uses these functions, so no party can supply a length. If they are wired up later they need a clamp to the pipe capacity and a cap on the iov count first.

## Routes tried

1. Read the four functions and confirmed which allocate by caller length: three of them.
2. Searched the tree for any caller of the splice, vmsplice and tee functions: none.
3. Compared with the published unbounded copy issue in the capsule load call: similar in kind, a different code path, so not a duplicate.
4. Checked the bounds inside each function: only tee is bounded.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
