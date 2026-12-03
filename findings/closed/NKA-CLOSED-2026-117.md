# NKA-CLOSED-2026-117: An aarch64 speculation load helper dereferences any pointer and masks nothing, but it has no caller

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | arch/aarch64 security/spectre |
| Location | kernel:src/arch/aarch64/security/spectre/load.rs:19-26 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The speculation load helper is a plain function that dereferences any raw pointer, and the CSDB after an unconditional load constrains nothing, so it does not implement index masking.

## Why it is not a finding

True and without a security effect at this commit. The function takes any *const T, dereferences it with no validity condition, and then issues CSDB with no index, bound or conditional select before it (kernel:src/arch/aarch64/security/spectre/load.rs:19-24), so it is not a Spectre v1 mitigation, and with the nomem option the compiler may also move the load across the barrier. A search over the tree finds only the definition and the re-export in kernel:src/arch/aarch64/security/spectre.rs:42, and no caller in the kernel, userland or verification code. With no caller nothing relies on it. A later use as a bounds check mitigation would get no protection from it.

## Routes tried

1. Read the function and confirmed both points of the claim.
2. Searched the whole tree for callers: only the definition and a re-export.
3. Duplicate check: none found.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
