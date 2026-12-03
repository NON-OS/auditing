# NKA-CLOSED-2026-032: Vector register state saved after a sleep in a foreign-guest trap could belong to another process

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | process/foreign guest supervision and scheduler FPU handling |
| Location | kernel:src/process/foreign/signal_fpu.rs:37-53 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

enter_fpu saves whatever vector registers are live after the guest thread slept in wait_raw. If the scheduler did not restore the guest's own state on switch in, the saved state would come from another process, leaking register contents between capsules and losing the guest's own.

## Why it is not a finding

The scheduler saves the vector state of every process it takes off the CPU and restores it before the process runs again, and the kernel itself never uses the vector unit. A voluntary yield saves at kernel:src/process/scheduler/preemption/yield_body/perform.rs:45. A process parked in the kernel comes back through resume_kernel_thread, which calls restore_fpu_state before returning (kernel:src/arch/x86_64/context/switch/kernel_thread.rs:67-74). The kernel target disables mmx, sse and avx and uses soft float (kernel:x86_64-nonos.json:21-22), so the unit is unchanged between the restore and the save in enter_fpu.

## Routes tried

1. Checked the save on switch out for the yield path (perform.rs:45) and the preemption path (kernel:src/process/scheduler/preemption/switch.rs:35): present, written to a per-process slot.
2. Checked the restore on switch in for kernel-thread resume (kernel_thread.rs:67-74), user-frame resume (kernel:src/arch/x86_64/context/switch/resume.rs:68-72) and first entry: present. With no saved slot the unit is initialised clean, so nothing leaks.
3. Looked for kernel code that uses vector registers between the restore and enter_fpu: the target spec disables them, and a grep for target_feature enables, xmm and SIMD inline assembly in src found none.
4. Checked a run_on call without a switch: the same process continues and the unit is untouched.
5. Not checked: which XSAVE component mask FpuState::save covers (kernel:src/process/userspace/types.rs:99-121). That is a separate question from this claim.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
