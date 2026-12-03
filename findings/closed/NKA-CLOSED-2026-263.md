# NKA-CLOSED-2026-263: Ed25519 field serialization is non-canonical for residues minus 1 to minus 19, with no forgery or acceptance change reachable

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_ed25519 (field serialization, point decoding) |
| Location | kernel:userland/nonos_ed25519/src/field/serialize.rs:56-75; kernel:userland/nonos_ed25519/src/field/compare.rs:21-23; kernel:userland/nonos_ed25519/src/point/pack.rs:24-32,62-65 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the canonical-reduction test in the field-element serializer starts from an unsigned form of the carry, so for field elements equal to minus k with k from 1 to 19 it returns a value 19 above the canonical encoding, which makes the parity test and point decompression pick the wrong sign.

## Why it is not a finding

The arithmetic claim is true at the commit: the carry chain starts at (h[0] + 19) >> 26 on balanced limbs (kernel:userland/nonos_ed25519/src/field/serialize.rs:64-73), so for a value in the range minus 19 to minus 1 no 19 is subtracted and the output is 19 above the canonical bytes. The independent check confirmed this with a transliteration of the function into another language, not with the Rust build. It has no security effect because reaching it needs a point whose x or y coordinate is a small number from 1 to 19 in magnitude, and nobody holds a discrete logarithm for such points. Verification rejects keys and R values without large order (kernel:userland/nonos_ed25519/src/signature.rs:134-139), and the final comparison packs both sides, so a false accept would need the attacker to land on such a point, which needs that discrete logarithm (kernel:userland/nonos_ed25519/src/signature.rs:148-155). Equality and zero tests stay correct. Honest keys hit these residues with probability about 2 to the minus 250. The kernel's own copy is byte identical over the serializer. It is a correctness note worth fixing with the reference carry form and a test for the nineteen values.

## Routes tried

1. Checked the small-order route (y = minus 1): verification rejects it by the large-order test.
2. Checked forgery through the packing collision: it needs the discrete logarithm of a point with a tiny coordinate, so it is not reachable.
3. Checked a wrong-sign decode of an attacker's key or R: it decodes to another point of unknown discrete logarithm, giving at most a disagreement with other implementations on crafted keys.
4. Checked the kernel's copy of the serializer: identical text over the cited lines, same reasoning.
5. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit plus a transliteration of the serializer into a scripting language to confirm the arithmetic. The Rust code was not built and nothing was run on a booted system.
- Every cited line was re-read at the commit before this write-up.
