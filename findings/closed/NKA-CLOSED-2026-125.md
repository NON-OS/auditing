# NKA-CLOSED-2026-125: riscv64 SBI inline assembly writes registers it does not declare, in functions nothing calls

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | riscv64 SBI wrappers |
| Location | kernel:src/arch/riscv64/sbi/console.rs:19-30; kernel:src/arch/riscv64/sbi/reset.rs:25-38; kernel:src/arch/riscv64/sbi/rfence/sfence_vma.rs:23-45; kernel:src/arch/riscv64/sbi/rfence/sfence_vma_asid.rs:23-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said several riscv64 SBI inline assembly blocks overwrite a0, a1 and a7 without declaring them, so the compiler could keep values in those registers across the call.

## Why it is not a finding

The assembly is written as described at the commit; for example console_putchar loads a7 and a0 by hand with only an in(reg) operand (kernel:src/arch/riscv64/sbi/console.rs:19-23). It has no security effect because a search of the source found no call site for console_putchar, console_getchar, the remote fence functions or system_reset beyond their definitions and re-exports (kernel:src/arch/riscv64/sbi/mod.rs:35, kernel:src/arch/riscv64/mod.rs:40), riscv64 is not a release target (kernel:src/lib.rs:29-36), and no attacker data reaches any operand. It is a soundness defect worth fixing before the functions are used, by pinning operands to their ABI registers.

## Routes tried

1. Searched for callers of the SBI console, fence and reset functions: none.
2. Checked the build target: refused without the preview feature, and the preview boot halts at the VM port check.
3. Checked whether attacker data reaches an operand: none.
4. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
