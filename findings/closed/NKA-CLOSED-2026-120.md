# NKA-CLOSED-2026-120: aarch64 v2m interrupt range check can overflow on a hostile device tree, but the intended refusal also halts boot

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 device tree MSI parsing |
| Location | kernel:src/arch/fdt/find/msi/spis.rs:40-44 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said spi_range_ok computes 1020 minus base on u32 without checking base is at most 1020, so a device tree with a large arm,msi-base-spi makes the kernel abort at boot instead of refusing the tree cleanly.

## Why it is not a finding

The observation is true at the commit. kernel:src/arch/fdt/find/msi/spis.rs:43 evaluates count <= 1020 - base after checking only base >= 32 and count != 0, and the profiles set overflow-checks = true and panic = abort (kernel:Cargo.toml:1632, :1641, :1649), so base 2000 panics. A host-only arithmetic check with overflow checks on gave the same panic; the kernel itself was not built or run. It has no security effect because the intended outcome, a bad-cells refusal, also stops the boot: the refusal path ends in kernel:src/arch/aarch64/boot/entry.rs:50-53 and kernel:src/arch/aarch64/boot/refuse.rs:28-37 which halt the boot CPU before any user space exists. Only whoever supplies the device tree can reach it, and that party already controls boot. The only difference is the console message. It is a robustness bug worth fixing by checking base <= 1020 first.

## Routes tried

1. Looked for an earlier check that stops base above 1020: none.
2. Confirmed the build profiles trap overflow, and a host test of the same expression panics.
3. Compared the effect with the designed refusal: both halt the boot CPU before user space, no memory effect.
4. Checked whether riscv64 reaches the same function: not verified.
5. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
