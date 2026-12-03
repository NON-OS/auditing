# NKA-CLOSED-2026-122: The riscv64 trap entry leaves the user's tp in place, but no user code can run on riscv64 at this commit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | arch/riscv64 trap entry and cpu id |
| Location | kernel:src/arch/riscv64/asm/trap.S:19-47; kernel:src/arch/riscv64/cpu/id.rs:22-31; kernel:src/arch/riscv64/context/restored.rs:30-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

On a trap from user mode the riscv64 entry saves the user's tp and runs kernel code with it, and the kernel derives the CPU id from tp, so user code controls the id.

## Why it is not a finding

The defect is real but no user mode code can run on riscv64 at this commit. The from-user path saves the registers and calls riscv64_trap_dispatch with tp unchanged (kernel:src/arch/riscv64/asm/trap.S:30-47), and cpu_id is read from tp (kernel:src/arch/riscv64/cpu/id.rs:22-31), so after a user trap the id is the user's value. But the boot stops first: init_vm_and_protection calls require_vm_port (kernel:src/kernel_core/init/entry/init_vm_and_protection.rs:27), which on riscv64 prints that the VM layer is not ported and halts (kernel:src/arch/paging/ported.rs:23-31). The code that starts capsules is never reached, and the other harts take no user work, so no user program exists to set tp and make a call. If riscv64 is ported, this would need fixing first: any user process could panic the kernel or confuse per hart state.

## Routes tried

1. Looked for a tp reload in the trap dispatch and anywhere on the trap path: none found.
2. Traced the boot from the riscv64 entry to require_vm_port: it halts unconditionally.
3. Checked the other harts: the secondary entry takes no user work.
4. Duplicate check: none found.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
