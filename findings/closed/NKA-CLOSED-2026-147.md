# NKA-CLOSED-2026-147: Ed25519 field serialisation is non-canonical for residues -1 to -19, with no effect on verification

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Ed25519 field serialisation |
| Location | kernel:src/crypto/asymmetric/ed25519/field/serialize.rs:64-75; kernel:src/crypto/asymmetric/ed25519/field/compare.rs:21-30,59-66; kernel:src/crypto/asymmetric/ed25519/point/pack.rs:24-32 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said fe_tobytes returns value plus 19 for field values between -19 and -1, so packing, equality and parity tests would misreport those values and a valid signature might be rejected or two forms of one point compare unequal.

## Why it is not a finding

The arithmetic defect is true at the commit. The reduction starts its carry chain from h0+19 on a signed value (kernel:src/crypto/asymmetric/ed25519/field/serialize.rs:64-73), so residues -1 to -19 serialise as 2^255-k and not p-k. It has no security effect because the output is still a deterministic one-to-one function of the residue. The first carry pass (kernel:src/crypto/asymmetric/ed25519/field/serialize.rs:26-62) brings every form of a residue to the same balanced value, so two forms of one point do not compare unequal at kernel:src/crypto/asymmetric/ed25519/signature.rs:146. The wrong outputs are at or above p and collide with no canonical output, so equality and zero tests stay correct (kernel:src/crypto/asymmetric/ed25519/field/compare.rs:26-30,59-66). The only deviation is the parity from fe_is_odd (compare.rs:21-23), which can make a point with x equal to plus or minus a small value decode as its negation (kernel:src/crypto/asymmetric/ed25519/point/pack.rs:29,62-65). Using such a point needs its discrete logarithm, which nobody has, and small-order points are still rejected (kernel:src/crypto/asymmetric/ed25519/signature.rs:125-130). Nothing was run in the kernel. It is a correctness defect worth fixing: start the carry from the ref10 form.

## Routes tried

1. Ported the reduction to a Python model and confirmed residues -1 to -19 give 2^255-k while thousands of random and edge residues are canonical.
2. Tried to find one residue with two different outputs depending on limb form, which the scenario needs: none found in 50 random forms per residue.
3. Tried to find a collision of a wrong output with another residue: none, 39 residues gave 39 distinct byte strings.
4. Analysed the parity deviation in encoding and decoding: it needs a discrete logarithm of a fixed point, so no forgery or leak was found. The decode case was not fully modelled.
5. Checked for a duplicate: none among published findings. A similar pattern in a userland crate is a separate item.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
