# NKA-CLOSED-2026-130: ACPI WDAT and LPIT register addresses are taken from firmware tables with no allowlist, but no write is ever made

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 ACPI WDAT and LPIT parsers |
| Location | kernel:src/arch/x86_64/acpi/parser/other/wdat_decode.rs:47-62; kernel:src/arch/x86_64/acpi/parser/other/wdat_run.rs:48-54; kernel:src/arch/x86_64/watchdog/wdat.rs:41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said WDAT instruction registers and the LPIT counter address come straight from the ACPI table and the kernel then reads, and for WDAT writes, that port or memory address with no allowlist in the parser.

## Why it is not a finding

The missing address restriction is true at the commit (kernel:src/arch/x86_64/acpi/parser/other/wdat_decode.rs:47-51 and kernel:src/arch/x86_64/acpi/hw/gas.rs:142-154), but the implied write does not happen. The only wdat_action caller passes writes=false (kernel:src/arch/x86_64/watchdog/wdat.rs:41), and run() returns a switched error before any bus access when the action has a write (kernel:src/arch/x86_64/acpi/parser/other/wdat_run.rs:48-54). LPIT is read-only, and its MSR path is limited to seven residency MSRs. It has no security effect: the address is chosen only by firmware, the syscall caller can choose only a table index and must be the registered acpi service (kernel:src/syscall/microkernel/acpi/lpit.rs:31-37), and firmware able to point a counter at RAM already controls the machine. It is defence-in-depth worth adding before any write caller exists.

## Routes tried

1. Searched for any wdat_action caller with writes=true: none.
2. Checked whether a capsule can pick the LPIT or WDAT address or action: no, only an index, and only the acpi service.
3. Checked whether the register access layer refuses RAM: it does not, but firmware is the only source.
4. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
