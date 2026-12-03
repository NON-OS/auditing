# NKA-CLOSED-2026-166: A posture line is printed for every refused ACPI grant, past the bound on refusal log lines

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | hardware broker, ACPI region report |
| Location | kernel:src/hardware/broker/acpi/report.rs:38-45,59-74; kernel:src/hardware/broker/acpi/refusal_told.rs:17-39 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that the refusal log is limited to 64 distinct lines, but the posture line that follows is printed on every refusal. A capsule that owns the ACPI service could flood the serial log while the grant lock is held.

## Why it is not a finding

The observation is true at the commit. refused() prints the region line only up to the bound, then calls posture() every time (kernel:src/hardware/broker/acpi/report.rs:44), and posture() ends in one serial write (report.rs:74). The effect is only a log flood and added latency for other serial writers and other ACPI grants, driven by the one capsule that owns the ACPI service (kernel:src/syscall/microkernel/acpi/owner_gate.rs:25-28). The line carries counters only (report.rs:61-73), so it cannot inject text, and nothing was found that takes a security decision from the log. No memory, confidentiality or integrity effect was found. It is a robustness note worth fixing: print the posture line only when the refusal is not quiet.

## Routes tried

1. Looked for a rate limit on the report, print and serial write path and on the ACPI region and PCI syscalls: none found.
2. Checked whether a capsule can already write the serial log: capsule debug and stdout writes are compiled out of release profiles (kernel:src/syscall/microkernel/debug.rs:39-41,83-85), so this is a kernel line a capsule can drive, but only a high privilege capsule.
3. Checked the lock: the serial write runs while the grant lock is held on the memory and PCI routes (kernel:src/hardware/broker/acpi/memory_grant.rs:47-48; kernel:src/hardware/broker/acpi/pci_admit.rs:48-52). That serialises ACPI grants only.
4. Compared with the published findings list: the RAM log and serial tail item is a different logging issue.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
