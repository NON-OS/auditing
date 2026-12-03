# NKA-CLOSED-2026-151: RSA-PSS verification underflows and aborts for a very small public modulus

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | RSA signature verification |
| Location | kernel:src/crypto/asymmetric/rsa/pss.rs:76-90, kernel:src/crypto/asymmetric/rsa/pss.rs:113-117, kernel:src/crypto/asymmetric/rsa/pss.rs:134-138 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

verify_pss does no lower bound check on the key size before subtracting hash and salt lengths from the encoded message length, so a public key with a tiny modulus would cause an integer underflow and a kernel abort.

## Why it is not a finding

The observation is true at the commit. verify_pss computes em_len from key.bits (kernel:src/crypto/asymmetric/rsa/pss.rs:78-80) and subtracts at :115 and :136 with no guard, and the key size comes from the modulus length with no minimum (kernel:src/crypto/asymmetric/rsa/keys.rs:125-137). The release profile has overflow checks on and panic set to abort (kernel:Cargo.toml:1633-1649), so such a key would abort the kernel. It has no security effect at this commit because no kernel code calls verify_pss or create_public_key outside the rsa module, so no attacker bytes can become a public key, and kernel generated keys are refused below 1024 bits (kernel:src/crypto/asymmetric/rsa/keys.rs:59-61). It is a robustness note worth fixing: return false when the key is too small, as sign_pss already does at kernel:src/crypto/asymmetric/rsa/pss.rs:34-36.

## Routes tried

1. Checked the arithmetic for key.bits equal to zero and for em_len below the hash and salt sizes: the underflows hold by reading.
2. Looked for a bound elsewhere: only at key generation and in the signing function, not for a parsed public key.
3. Searched for callers of verify_pss and create_public_key outside the rsa module: only a re-export and a host test crate that does not call verify_pss.
4. Checked for a duplicate: a different private finding covers the top bit mask in the same function, not this length underflow, so it is not a duplicate.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
