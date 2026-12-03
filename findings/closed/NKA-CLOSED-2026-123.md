# NKA-CLOSED-2026-123: riscv64 secondary hart start assumes hart ids 0 to count and never records the boot hart

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | riscv64 boot and multicore bring-up |
| Location | kernel:src/arch/riscv64/boot/multicore/start_harts.rs:27-45; kernel:src/arch/riscv64/boot/dtb_adapter/devices.rs:42-47; kernel:src/arch/riscv64/boot/info/types.rs:59 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said riscv64 bring-up treats hart ids as the integers 0 to hart_count, never records the real boot hart, and spins forever if a hart does not come online, so an unusual device tree could hang or halt boot.

## Why it is not a finding

The observation is true at the commit. The device tree adapter keeps only the hart count (kernel:src/arch/riscv64/boot/dtb_adapter/devices.rs:42-47), boot_hart stays at its default 0 (kernel:src/arch/riscv64/boot/info/types.rs:59), start_harts iterates 0 to count and halts on a start error (kernel:src/arch/riscv64/boot/multicore/start_harts.rs:27-40), and the online wait has no timeout (lines 43-45). It has no security effect because riscv64 is not a release target (kernel:src/lib.rs:29-36, kernel:docs/release/0.9.2-supported-hardware.md:13), the boot stops at kernel:src/arch/paging/ported.rs:24-31 in any case, and only the party that supplies the device tree or firmware can trigger it. Hart-indexed arrays are bounds checked (kernel:src/arch/riscv64/boot/stack/state.rs:34-40), so there is no memory corruption. It is a bring-up bug worth fixing before the port lands.

## Routes tried

1. Searched for any assignment of boot_hart: none.
2. Checked whether hart-indexed arrays are indexed without checks: they are checked.
3. Checked whether a release build reaches the path: no, riscv64 is refused without the preview feature and halts at the VM port check.
4. Considered a lower-privileged adversary: none, only the device tree or firmware supplier.
5. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
