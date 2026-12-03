# NKA-CLOSED-2026-108: Bootloader loader::validate program-header walk can wrap its offset, a duplicate of an existing finding on unused code

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos-bootloader loader::validate |
| Location | kernel:nonos-bootloader/src/loader/validate/program.rs:93-104 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the program-header walk in the bootloader's loader validation module adds an attacker-controlled e_phoff to an index with unchecked arithmetic and then forms a reference at that address with no alignment check.

## Why it is not a finding

This is the same bug as NKA-2026-061, which records the program-header walk adding an unbounded e_phoff with wrapping arithmetic in a build without overflow checks. The lines are the same (kernel:nonos-bootloader/src/loader/validate/program.rs:93-104), the wrap is the same, and the missing alignment check behind the comment that claims one is the same. NKA-2026-061 has not been published at the time of this write-up; the id is named because the content matches it exactly. One extra fact from the independent check: no caller of this module's validation functions exists outside the module at this commit, since the live loader uses a different validator, so the code is unreachable today.

## Routes tried

1. Re-read the lines and confirmed the unchecked additions and the unaligned cast.
2. Searched the whole tree for callers of the validation functions: only definitions and re-exports exist.
3. Compared with the existing finding: same lines, same wrap, same missing check.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
