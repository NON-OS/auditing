# NKA-CLOSED-2026-152: Big integer modular exponentiation paths named constant-time are not constant-time and sit under RSA private key operations

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | big integer and RSA arithmetic |
| Location | kernel:src/crypto/util/bigint/modular/modexp.rs:39-47, kernel:src/crypto/util/bigint/modular/modexp.rs:74-78, kernel:src/crypto/util/bigint/modular/montgomery.rs:65-70, kernel:src/crypto/asymmetric/rsa/keys.rs:143-147 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The functions mod_pow_ct and mod_pow_montgomery_ct loop over the exponent length, normalise variable-length values and end with a data-dependent compare, so they are not constant-time, and the RSA private operation uses them with secret exponents.

## Why it is not a finding

The observation is true at the commit. The loops run for exp.bits() (kernel:src/crypto/util/bigint/modular/modexp.rs:76-77), the Montgomery reduction ends with a compare and subtract on the data (kernel:src/crypto/util/bigint/modular/montgomery.rs:67-69), and ct_select and ct_swap normalise their results (kernel:src/crypto/util/bigint/bitops/methods.rs:47-79). It has no security effect at this commit because a timing observer needs a secret-exponent operation that a less-trusted party can trigger and time, and none exists: the only secret users are the RSA private operation (kernel:src/crypto/asymmetric/rsa/keys.rs:145-146) and RSA key generation, and nothing outside the crypto module calls them (the only reference is kernel:src/crypto/core/api/keygen.rs:36, whose generate_keypair has no caller). The TPM endorsement key does not use this code. It is worth fixing by renaming the functions as variable-time or removing the unused RSA private path.

## Routes tried

1. Checked each claimed data-dependent step by reading: loop count, normalisation, final subtraction, ordering compare.
2. Listed every caller of mod_pow with a secret operand: RSA private operation, key generation and primality testing.
3. Traced whether any syscall, capsule or network path reaches those callers: none found.
4. Did not run a timing measurement; none was needed once no caller is reachable.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
