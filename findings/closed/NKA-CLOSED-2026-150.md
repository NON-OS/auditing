# NKA-CLOSED-2026-150: RSA-PSS verification tests the wrong bit of the top byte (duplicate of NKA-2026-074)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel RSA-PSS verification |
| Location | kernel:src/crypto/asymmetric/rsa/pss.rs:52-54; kernel:src/crypto/asymmetric/rsa/pss.rs:120-124; kernel:src/crypto/asymmetric/rsa/pss.rs:228-232 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that RSA-PSS verify checks the lowest bit of the first masked byte instead of the leftmost bit that RFC 8017 requires to be zero, so about half of valid signatures are rejected and some malformed encodings are accepted.

## Why it is not a finding

This is the same bug as NKA-2026-074, at the same lines and with the same mechanism. At the commit the signer clears the top bit with 0xFF >> top_bits (kernel:src/crypto/asymmetric/rsa/pss.rs:52-54), while verify builds the mask as 0xFF >> (8 - top_bits), which is 0x01 for a one-bit gap, and requires that masked bit to be zero (kernel:src/crypto/asymmetric/rsa/pss.rs:120-124, and again for the SHA-384 variant at kernel:src/crypto/asymmetric/rsa/pss.rs:228-232). It has no caller outside the rsa module beyond the re-export at kernel:src/crypto/asymmetric/rsa/mod.rs:42, so it is already recorded there as informational and is not scored again.

## Routes tried

1. Re-read the mask lines and the signer clear at the commit; the claim matches the code.
2. Searched the kernel, bootloader and userland for callers of verify_pss, verify_pss_sha384 and sign_pss; only the definition and the re-export were found.
3. Compared with the published findings by content and matched NKA-2026-074 on the same lines and the same effect.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
