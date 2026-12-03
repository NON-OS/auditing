# NKA-CLOSED-2026-140: Unused SMM integrity check compares memory to a hash of itself and trusts flags it set

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 SMM module |
| Location | kernel:src/arch/x86_64/smm/manager/handlers.rs:30-70; kernel:src/arch/x86_64/smm/manager/verify.rs:25-77; kernel:src/arch/x86_64/smm/manager/protection_intel.rs:23-44; kernel:src/arch/x86_64/smm/manager/protection_amd.rs:23-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the SMM integrity verification hashes handler memory and later compares it with that same stored hash, and marks regions as protected from flags it sets itself, so a pass says nothing about SMRAM.

## Why it is not a finding

All four points are true at the commit. The handler hash is taken from the same bytes it is later checked against (kernel:src/arch/x86_64/smm/manager/handlers.rs:30-68; kernel:src/arch/x86_64/smm/manager/verify.rs:35-50). The lock bit is set before the open bit is cleared and regions are then marked protected without a read-back (kernel:src/arch/x86_64/smm/manager/protection_intel.rs:24-42; kernel:src/arch/x86_64/smm/manager/protection_amd.rs:24-36; kernel:src/arch/x86_64/smm/manager/detect_intel.rs:64-70). verify_integrity trusts those flags (kernel:src/arch/x86_64/smm/manager/verify.rs:68-73), and SMRAM is read through a raw pointer with no mapping check (kernel:src/arch/x86_64/smm/hw/smram.rs:19-26). It has no security effect because nothing calls any of it: the module is declared at kernel:src/arch/x86_64/mod.rs:46 and its entry points have no caller. No kernel decision reads the result and no claim in the claims register relies on it. It is a code-quality note worth fixing: delete the module, or base verification on a measured reference and read-back values.

## Routes tried

1. Looked for a reference hash elsewhere (signed table or measurement): none in the module.
2. Searched for any caller of the module's entry points outside it: none.
3. Checked the claims register for an SMM or SMRAM claim: none.
4. Checked for a duplicate among published findings: none matched. Whether the chipset freezes the open bit after lock was not checked.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
