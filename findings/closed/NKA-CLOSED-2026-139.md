# NKA-CLOSED-2026-139: Unused SMM runtime protection code writes an MSR with bit constants that look wrong

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 SMM module |
| Location | kernel:src/arch/x86_64/smm/advanced/runtime.rs:23-45; kernel:src/arch/x86_64/smm/constants/msr.rs:26-28 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the SMM runtime protection routine writes MSR 0x4E0 using bit constants that probably do not match the processor manual and could fault or leave the intended protection off.

## Why it is not a finding

The code matches the description at the commit: the constants are 0x1 and 0x2 for MSR 0x4E0 (kernel:src/arch/x86_64/smm/constants/msr.rs:26-28), and the routine sets bit 0, logs success without a read-back, then sets bit 1 (kernel:src/arch/x86_64/smm/advanced/runtime.rs:30-40). Whether the bit layout is wrong could not be checked against the processor manual in the sandbox, so that part is unverified recollection. It has no security effect because nothing calls it. The module is declared at kernel:src/arch/x86_64/mod.rs:46 and its entry points have no caller outside the module, and no claim in the audit claims register depends on it. No capsule, syscall, device or boot medium reaches it. If wired in, the worst result would be a boot-time fault or a misleading log line. It is a code-quality note worth fixing: delete the unused module or use manual-verified bit positions and read back the result.

## Routes tried

1. Looked for a check before the write: only a vendor check exists, with no capability probe and no read-back.
2. Searched for callers of smm::, arch::smm, SMM_MANAGER and enable_runtime_protection outside the module: none (two unrelated hits in a PIC file and a different integrity function).
3. Tried to settle the bit layout offline: not possible without the manual.
4. Checked the claims register for an SMM claim: none. Checked for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
