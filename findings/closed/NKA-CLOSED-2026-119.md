# NKA-CLOSED-2026-119: aarch64 virtual_offset reads an EL2 register but is never called

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 generic timer offset |
| Location | kernel:src/arch/aarch64/timer/generic/offset.rs:19-33 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said virtual_offset reads CNTVOFF_EL2, an EL2 register, while the kernel runs at EL1, so calling it would raise an undefined-instruction exception.

## Why it is not a finding

The observation is true at the commit. The kernel drops to EL1 at entry (kernel:src/arch/aarch64/asm/start.S:43 and :157, kernel:src/arch/aarch64/asm/suspend.S:196, macro in kernel:src/arch/aarch64/asm/el2.h:25), and the mrs of cntvoff_el2 at kernel:src/arch/aarch64/timer/generic/offset.rs:22 would fault at EL1. It has no security effect because virtual_offset, physical_to_virtual and virtual_to_physical have no caller in the source, and nothing from a syscall, capsule or device reaches them. The entry code also writes zero to cntvoff_el2 (kernel:src/arch/aarch64/asm/el2.h:48), so the offset is known to be 0. It is dead code worth deleting.

## Routes tried

1. Searched for callers of the three functions and for cntvoff: only the definitions, the re-export in kernel:src/arch/aarch64/timer/generic.rs:29 and the entry macro.
2. Checked whether the kernel could stay at EL2 so the read is legal: the drop to EL1 is on every entry path found.
3. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
