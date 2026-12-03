# NKA-CLOSED-2026-133: Legacy IDT gate builder reads a handler address from a zero-sized function item but is not called at boot

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 legacy IDT setup |
| Location | kernel:src/arch/x86_64/idt/entry_types.rs:21-30; kernel:src/arch/x86_64/idt/entry_idt.rs:45-69; kernel:src/arch/x86_64/idt/ops/init_exceptions.rs:22-64 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the legacy IDT gate builder takes the handler address from a generic argument that is a zero-sized function item, so every gate would receive a wrong offset.

## Why it is not a finding

The observation is true at the commit. FnPtr is implemented for every Copy type and addr() reads 8 bytes from the address of its argument (kernel:src/arch/x86_64/idt/entry_types.rs:21-29). The gate functions are generic over it (kernel:src/arch/x86_64/idt/entry_idt.rs:45-69) and are called with extern function names, which are zero-sized items and not function pointers (kernel:src/arch/x86_64/idt/handlers/isr_exceptions.rs:24; kernel:src/arch/x86_64/idt/ops/init_exceptions.rs:23). It has no security effect because this init path is not on the boot path. arch::x86_64::idt::init (kernel:src/arch/x86_64/idt/ops/init.rs:30-48) is called only from arch::x86_64::api::init (kernel:src/arch/x86_64/api.rs:21) and arch::nonos_boot::init_early (kernel:src/arch/nonos_boot.rs:28), and neither has a caller. The live boot builds its tables in sys::idt::setup (kernel:src/sys/idt/setup.rs:30-43) and interrupts::init_idt (kernel:src/boot/main/core_init/cpu_tables.rs:41-49). No capsule, syscall, device or boot input reaches this code, and if it were wired in the result would be a boot halt from a programming error, not something an attacker steers. It is worth fixing as robustness: take a function pointer or an address instead of a blanket trait, or delete the legacy builder.

## Routes tried

1. Checked whether the isr_N names are function pointers that would coerce: they are extern block declarations, so no.
2. Searched for callers of the legacy idt::init, x86_64::init, init_with_acpi and arch::boot: none.
3. Identified the IDT that is actually loaded at boot (sys::idt and interrupts::idt) and confirmed it does not use this builder.
4. Checked for a duplicate among published findings: none matched.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
