# NKA-CLOSED-2026-168: Certificate validity dates are not checked when the clock reads before 2020

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule certificate verification |
| Location | kernel:src/kernel_core/process_spawn/capsule_spawn/from_vfs/validity_clock.rs:20-29; kernel:src/security/nonos_id_cert/verify/checks.rs:36-43 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that when the wall clock reads below 1_577_836_800_000 ms the validity window of a capsule certificate is skipped, so a party who controls the clock could run capsules with expired certificates.

## Why it is not a finding

The observation is true at the commit: an implausible clock gives None, and None skips the valid_from and valid_until checks (checks.rs:36-43). It has no security effect for an attacker who is in scope. The signature, trust anchor epoch and revocation checks still run (checks.rs:27-35). No syscall can set the clock below 2020, because the time adjust call accepts only targets from 2025-01-01 (kernel:src/syscall/microkernel/time/offset.rs:20-25). Only boot media, firmware or the real time clock under physical control can do it, and that party already controls the loader. The comments record this as a design trade-off (validity_clock.rs:17-26; kernel:src/kernel_core/process_spawn/capsule_spawn/from_vfs/load/trust.rs:27-33). Boot and instance spawns pass None always (kernel:src/kernel_core/process_spawn/capsule_spawn/instance/mod.rs:105-113). Worth recording as a design note: use a floor time instead of skipping.

## Routes tried

1. Checked whether None means fail or skip: it means skip, so the claim holds.
2. Checked the software route to a clock below 2020: the time adjust clamp stops it.
3. Checked the firmware and RTC route: open only to boot media or physical access.
4. Compared with the published findings list: nothing matches. A separate unscored note, that a holder of the time set right can move the clock within 2025 to 2100, was not traced and is not part of this case.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
