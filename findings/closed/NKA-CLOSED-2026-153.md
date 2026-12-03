# NKA-CLOSED-2026-153: RSA CRT recombination can return a wrong value when q is larger than p (same defect as an earlier informational case, no caller)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel RSA private operation and big-integer subtraction |
| Location | kernel:src/crypto/asymmetric/rsa/keys.rs:65-66; kernel:src/crypto/asymmetric/rsa/keys.rs:149; kernel:src/crypto/util/bigint/arithmetic/sub.rs:23-26 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that the RSA CRT recombination subtracts with a BigUint operator that returns zero when the result would be negative, so with q larger than p the private operation can return a value that is wrong modulo p.

## Why it is not a finding

This duplicates an earlier candidate for the same line, which an independent check kept only as informational dormant code. The arithmetic observation is true at the commit: the subtraction returns zero when self is smaller than other (kernel:src/crypto/util/bigint/arithmetic/sub.rs:23-26), keys.rs computes diff with that operator (kernel:src/crypto/asymmetric/rsa/keys.rs:149), and p and q are drawn independently and never ordered (kernel:src/crypto/asymmetric/rsa/keys.rs:65-66). It has no security effect at this commit because nothing produces an RSA private-key output: the only keygen caller returns just n and d (kernel:src/crypto/core/api/keygen.rs:35-39) and has no caller in src, and the private operation is called only inside the rsa module. No NKA id was assigned to the earlier case. It is a robustness note worth fixing: reduce m2 modulo p with a non-saturating subtraction and verify the result with the public exponent.

## Routes tried

1. Re-read keys.rs:149 and sub.rs:23-26; with q larger than p and m2 above p + m1 the difference becomes zero, so the claim holds by reading.
2. Searched the whole tree for callers of rsa_private_operation, sign_pkcs1v15, sign_pss and OAEP decrypt outside the rsa module; none feed a result to any caller that exposes it.
3. Checked the only RSA key generation caller, which returns n and d and no CRT parameters, and which itself has no caller in src.
4. Checked published findings and closed cases by content for the same line; no NKA id covers it.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
