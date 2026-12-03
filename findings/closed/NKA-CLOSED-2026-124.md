# NKA-CLOSED-2026-124: riscv64 user illegal instruction handling can loop or halt, but no user task can exist at this commit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | riscv64 trap handling |
| Location | kernel:src/arch/riscv64/interrupts/handlers/exception.rs:25-44; kernel:src/arch/riscv64/fpu/lazy.rs:23-40 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said a user task executing an illegal instruction on riscv64 is never killed by the common fault policy: the handler either re-enables the FPU and retries the same instruction forever, or halts the hart.

## Why it is not a finding

The handler logic is as described at the commit. User illegal instructions go to illegal_from_user (kernel:src/arch/riscv64/interrupts/handlers/exception.rs:28, :33-44), whose lazy FPU path returns true whenever the task has a slot without checking the instruction or the FPU state (kernel:src/arch/riscv64/fpu/lazy.rs:23-40), and every other branch calls fatal, which halts the hart. It has no security effect because no user task can exist on riscv64 at this commit: boot reaches require_vm_port, which halts unconditionally on riscv64 (kernel:src/arch/paging/ported.rs:24-31, called from kernel:src/kernel_core/init/entry/init_vm_and_protection.rs:27), before any capsule is created. riscv64 is also not a release target (kernel:src/lib.rs:29-36). It is a latent defect to fix before the port lands.

## Routes tried

1. Checked whether a U-mode task can run on riscv64: no, boot halts first.
2. Checked whether riscv64 is shippable: it is refused without the preview feature and the release notes say it does not build into a kernel.
3. Checked whether any existing check stops the retry loop: none, so the defect is real once ported.
4. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
