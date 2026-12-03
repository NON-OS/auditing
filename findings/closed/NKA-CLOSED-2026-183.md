# NKA-CLOSED-2026-183: Signal number 64 would overflow a 64-bit shift and abort the kernel, but no caller can pass it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel signal subsystem |
| Location | kernel:src/process/signal/state/core.rs:64-69; kernel:Cargo.toml:1633-1641 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Signal 64 is accepted by the bound checks but is stored as 1u64 shifted by 64, which overflows, and release builds check overflow and abort on it.

## Why it is not a finding

Informational. The observation is true at the commit: mask_of accepts signo below SIG_COUNT of 65 and computes 1u64 << 64 for 64 (kernel:src/process/signal/state/core.rs:64-69), and the release profile has overflow-checks on and panic set to abort (kernel:Cargo.toml:1633-1641), so reaching it would halt the kernel. But no route passes a caller-chosen signal number in. The kill syscall accepts only SIGINT, SIGTERM and SIGKILL and returns EINVAL otherwise (kernel:src/syscall/microkernel/kill.rs:24-26), and every other sender uses a fixed signal. Nothing is gained today. Making SIG_COUNT 64 or using checked_shl would remove the latent abort.

## Routes tried

1. Read the kill syscall and found it rejects every signal outside the three allowed ones.
2. Searched every use of the signal module outside src/process/signal and found only fixed signals such as SIGALRM, SIGSYS, SIGSEGV, SIGKILL and fault-mapped signals.
3. Checked the foreign guest signal path and found no shift that reaches mask_of.
4. Searched for callers of the handler install functions outside the signal module and found none.
5. An earlier worker boot test reported that the kill syscall refused 64 with -22; the refuter did not rerun it.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
