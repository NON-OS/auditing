# NKA-CLOSED-2026-128: ACPI lock release does an atomic compare-exchange at a firmware-chosen address with no alignment or span check

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 ACPI global lock release |
| Location | kernel:src/arch/x86_64/acpi/leave.rs:43-57; kernel:src/arch/x86_64/acpi/hw/fadt_decode.rs:225-228 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that when the ACPI service capsule exits, the kernel turns the FADT firmware control address plus 16 into a pointer and does a compare-exchange that clears two low bits, with only the start address range-checked.

## Why it is not a finding

The observation is true at the commit. The address comes from the FADT (kernel:src/arch/x86_64/acpi/hw/fadt_decode.rs:225-228), is range-checked only at its start (kernel:src/memory/unified/translate.rs:31-37), and is cast to an atomic reference with no alignment check (kernel:src/arch/x86_64/acpi/leave.rs:43-48). It has no security effect. The FADT registry is written once at boot (kernel:src/arch/x86_64/acpi/parser/fadt.rs:66) and no capsule can change it; the capsule only controls when the exit happens, and only the registered acpi service pid triggers it (kernel:src/hardware/broker/acpi/leave.rs:39-49). Firmware that picks a hostile address already runs before the kernel and can write any memory directly. It is a robustness and Rust-soundness note worth fixing by requiring alignment and a valid FACS signature first.

## Routes tried

1. Looked for a way for a capsule to set the FADT or firmware control address: none, single writer at boot.
2. Checked whether a non-ACPI capsule can trigger the path: no, the pid is checked.
3. Looked for an alignment or range check before the cast: none.
4. Asked whether hostile firmware gains anything it lacks: no.
5. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
