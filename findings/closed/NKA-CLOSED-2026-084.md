# NKA-CLOSED-2026-084: Guest memory reads in the Linux capsule allocate the caller's length first, but every caller bounds the length before the call

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_linux guest memory copy (guest/mem_copy.rs) |
| Location | kernel:userland/capsule_linux/src/linux/guest/mem_copy.rs:54-57; kernel:userland/capsule_linux/src/linux/guest/mem_copy.rs:62-72 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Guest::read allocates a zeroed buffer of the caller's length before any address check, so an uncapped syscall length could abort the personality instead of returning EFAULT.

## Why it is not a finding

The allocation is real (kernel:userland/capsule_linux/src/linux/guest/mem_copy.rs:54-57), but the precondition, a caller that passes a guest supplied length with no cap, does not exist at this commit. All call sites of read, read_at and read_into in capsule_linux were checked and each length is bounded before the call, so the largest single allocation is 1 MiB. For example the write path takes at most MAX_IO per round (kernel:userland/capsule_linux/src/linux/file/write.rs:46-48), the extended attribute path at most 65537, poll sets at most 256 descriptors, and datagram and stream gathers at most their buffer caps. Even if a caller were uncapped the effect would be an abort of the personality process of one family, which hurts only that family. A residual design note: the bound lives in every caller rather than in Guest::read, so a future uncapped caller would bring the issue back.

## Routes tried

1. Read the allocation at mem_copy.rs:54-57 and the chunk loop in read_into at :62-72 (MAX_SPAN is 1 MiB, kernel:userland/capsule_linux/src/linux/guest/mem.rs:21-24). Both hold as claimed.
2. Audited every call of read, read_at and read_into under src/linux. Fixed size reads were skipped; every variable length was found to carry a bound, for example file/write.rs:48, xattr answer, poll and select descriptor counts, DNS query length, iovec counts, unix message parts, pipe room, console and pty chunks, and the fork copy chunks.
3. Looked for any syscall register value that reaches Guest::read unbounded: none found.
4. Duplicate check against the published list: no match.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
