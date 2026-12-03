# NKA-CLOSED-2026-266: Variable-time steps on secret values in the secp256k1 arithmetic, GHASH and the AES S-box fall in an area the threat model says it does not cover

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_secp256k1, nonos_tls (GHASH, AES S-box) |
| Location | kernel:userland/nonos_secp256k1/src/field/arithmetic.rs:60-77; kernel:userland/nonos_secp256k1/src/field/ct.rs:32-44; kernel:userland/nonos_secp256k1/src/field/reduce.rs:28-40; kernel:userland/nonos_secp256k1/src/scalar/arithmetic.rs:27-82; kernel:userland/nonos_secp256k1/src/point/projective.rs:100-118 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the secp256k1 field and scalar code, GHASH and the AES S-box contain data-dependent branches and secret-indexed table lookups on key-derived values, although the signing path is described as avoiding branching on secrets.

## Why it is not a finding

The source facts hold, and a compile of the crate with a stable compiler at full optimisation kept the branches in the field and scalar code. The project's threat model says it claims nothing about timing and cache channels between capsules (kernel:docs/overview/threat-model-in-scope.md:60-70), and its TLS page already documents the AES S-box and GHASH leak and makes no constant-time claim (kernel:docs/security/tls-and-certificates.md:87). The only comments about branch-free behaviour are about the low-s normalisation and verification parts, and those are accurate for those functions. Nothing was timed and no route to recover a key was shown. Reaching it needs a co-resident capsule with a fine timer and many victim operations, which the model places out of scope. It is a hardening note: if the project later claims cross-capsule timing resistance, the secp256k1 half should be re-rated, because it signs with a long-lived wallet key.

## Routes tried

1. Checked that the branches exist in source: yes, in field subtraction, negation, reduction and scalar reduction, including a data-dependent loop in the wide scalar reduction.
2. Compiled the crate with a stable compiler (not the pinned nightly): the branches survive in the binary. The pinned toolchain was not tested.
3. Checked whether the project claims constant time for this path: not beyond the low-s and verify helpers.
4. Checked for a remote route: none found that makes a few-instruction difference measurable over a network; not tested.
5. Checked for duplicates: related informational notes exist for other crates, none for this one.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit plus one compile of the crate with a stable compiler and inspection of the emitted code. Nothing was timed or booted.
- Every cited line was re-read at the commit before this write-up.
