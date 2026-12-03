# NKA-CLOSED-2026-175: The heap free path trusts in-heap metadata and a public canary value, which weakens detection but adds no primitive

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel heap allocator |
| Location | kernel:src/memory/heap/types/dealloc_impl.rs:39-59; kernel:src/memory/heap/types/front.rs:43-73; kernel:src/memory/heap/constants.rs:18-19 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that the heap free path trusts canary_offset read from the header, that the redzone value is a public constant, and that a freed small block's next link can be steered, so heap hardening can be bypassed.

## Why it is not a finding

The observation is true at the commit: dealloc checks the magic and size, then reads the redzone at the stored offset (dealloc_impl.rs:50-51), the canary value and magic are public constants (constants.rs:18-19; also stated in kernel:docs/kernel/memory-and-paging.md:85), and the free list pop accepts any in-heap 16 aligned link (front.rs:43-57). It is not a bug on its own. Each part needs a prior kernel heap write, an overflow or a use after free, and none was named or found. An attacker with such a write can write the public canary value anyway, so the stored offset adds little. Plain double frees are still detected in practice because the free zeroes the magic (front.rs:69), though that was not tested. A detected corruption leaks the block and does not panic (dealloc_impl.rs:44-47,56-59). The note is worth acting on: use a per boot canary and check canary_offset against size.

## Routes tried

1. Checked whether the stored canary_offset gives more than the public constant: it does not.
2. Checked double free detection: the magic is zeroed on push, so a second free fails the magic test.
3. Checked the response to a detected corruption: it prints and leaks the block.
4. Looked for a reachable heap write primitive from a capsule: none named in the candidate, none found in this pass, and the whole tree was not searched.
5. Compared with the published findings list: the TCB never freed item is a different heap issue.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
