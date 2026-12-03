# NKA-CLOSED-2026-021: x86_64 APIC init can leave the initialized flag set after a failed map, but nothing calls that function

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 APIC (unused arch init path) |
| Location | kernel:src/arch/x86_64/interrupt/apic/init.rs:26-62; kernel:src/arch/x86_64/interrupt/apic/adopt.rs:29-43; kernel:src/arch/x86_64/interrupt/apic/timer_ops.rs:31-45 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The x86_64 APIC init function sets its initialized flag first and does not clear it when the MMIO map fails, leaving a null MMIO base that faults on first use, and it records audit entries for allocations that do not exist.

## Why it is not a finding

The reading of init is accurate (kernel:src/arch/x86_64/interrupt/apic/init.rs:28 sets the flag before the map step), but nothing calls arch x86_64 apic init, init_apic or timer_enable. The boot path calls apic::init where apic is crate::sys::apic (kernel:src/boot/main/core_init/init_core_systems.rs:18,35), a different module. The only live setter of the flag, adopt_bsp_state, returns NotInitialized when the xAPIC base is zero (kernel:src/arch/x86_64/interrupt/apic/adopt.rs:34-36). The constant audit records sit in the same uncalled functions, so the ledger never receives them.

## Routes tried

1. Searched the whole tree for a caller of the arch init, init_apic and timer_enable: none.
2. Tried adopt_bsp_state with a null base: refused at adopt.rs:34.
3. Checked whether the preemption install reaches timer_enable: it does not.
4. Not run: nothing was built or booted. If init were wired in, a failed map would give a ring 0 page fault at boot.

## Evidence

Checked independently of the original write-up: yes.

- Read the code and searched callers at the audited commit; nothing was built or run.
