# NKA-CLOSED-2026-116: aarch64 PSCI and SMCCC 32-bit call results are read as a full 64-bit value, so a zero-extended error would not look negative

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 PSCI and SMCCC firmware calls |
| Location | kernel:src/arch/aarch64/smccc/call.rs:28-55; kernel:src/arch/aarch64/psci/features/query.rs:21-27; kernel:src/arch/aarch64/security/spectre/answer.rs:34-40 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that 32-bit PSCI and SMCCC calls return their result in W0, but the kernel reads the whole X0 register as a signed 64-bit number, so firmware that leaves the upper half zero would make a negative error code look like a large positive value.

## Why it is not a finding

The observation is true at the commit. call() returns raw X0 as i64 (kernel:src/arch/aarch64/smccc/call.rs:28-55) and features() tests ret < 0 on that 64-bit value (kernel:src/arch/aarch64/psci/features/query.rs:21-27). It has no security effect. Only platform firmware could return a zero-extended value, and whether any firmware does so was not tested. If it did, the effects are a wrong capability report and a mitigation plan that over-reports a vulnerable state: answer.rs:34-40 turns the not-required code -2 into Unknown, which the decision code maps to the more protective choice (kernel:src/arch/aarch64/security/spectre/decide.rs:36-53). Zero-extension cannot produce the literal 0 that selects the call path, so the plan never becomes less protective. No capsule, syscall or network input reaches these calls. It is a robustness note worth fixing by truncating SMC32 results to i32 at the call site.

## Routes tried

1. Looked for a protection-weakening mitigation decision caused by a zero-extended result in answer.rs and decide.rs: none found.
2. Looked for a PSCI capability flag that gates a security decision: only the capability report uses them.
3. Checked the affinity and hardware-state calls: a zero-extended error still returns an error, only with a different code.
4. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
