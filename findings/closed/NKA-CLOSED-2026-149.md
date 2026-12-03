# NKA-CLOSED-2026-149: P-256 field square root uses a wrong exponent, so compressed point decoding always fails

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | P-256 elliptic curve arithmetic |
| Location | kernel:src/crypto/asymmetric/p256/field/power.rs:47-57 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The square root routine for the P-256 field raises to a constant that is not (p+1)/4, so decoding any 33-byte compressed P-256 point returns nothing.

## Why it is not a finding

The observation is true at the commit. The exponent at kernel:src/crypto/asymmetric/p256/field/power.rs:48 does not equal (p+1)/4, and the check r squared equals self at :49-52 then returns None, so kernel:src/crypto/asymmetric/p256/point/affine.rs:37-52 rejects every valid compressed point. The failure is closed: a wrong root is never returned. No party can reach it because every in-tree P-256 entry point parses 65-byte uncompressed keys (kernel:src/crypto/asymmetric/p256/ecdsa.rs:97-102, kernel:src/crypto/asymmetric/p256/ecdh.rs:44-51) and the compressed decoder has no caller. At worst a future caller would see a refused key, never an accepted wrong one. It is a functional defect worth fixing, with a round-trip test, or the decoder can be removed.

## Routes tried

1. Recomputed the exponent arithmetic in Python: the code constant differs from (p+1)/4, and 0 of 200 random quadratic residues passed with it.
2. Searched for callers of from_compressed and AffinePoint::from_bytes in the kernel, bootloader and userland: only definitions in the P-256 and P-384 modules.
3. Checked whether a wrong root could be returned as a point: no, the squared check returns None.
4. Checked the published and private findings by content for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
