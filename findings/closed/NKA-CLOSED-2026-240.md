# NKA-CLOSED-2026-240: Authenticator in the Nym gateway client branches on secret derived bits in source

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Nym network capsule (capsule_net_nym) |
| Location | kernel:userland/capsule_net_nym/src/crypto/polyval/dot.rs:28-36; kernel:userland/capsule_net_nym/src/crypto/polyval/mul_x.rs:27-27; kernel:userland/capsule_net_nym/src/crypto/polyval/mul_x_inv.rs:27-27 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The polynomial hash used by the AES-GCM-SIV code in the gateway client has source level branches on bits of the secret derived hash key and accumulator, unlike the table free AES beside it. The candidate suspected a timing observer could learn bits of the key.

## Why it is not a finding

The observation is true at the commit: the source branches on secret derived bits at dot.rs:30, mul_x.rs:27 and mul_x_inv.rs:27. It has no demonstrated security effect. The refuter copied the three functions into a library and compiled them with the pinned toolchain at the capsule's optimization level, and every data dependent conditional became a conditional move, with the only jumps being loops of fixed length. The only peer of these calls is the gateway, which already holds the key. Nothing guarantees the same output across compiler versions, other targets or a debug build, so writing the conditionals as masks and checking the emitted code in the build is a hardening fix worth making. The real capsule build, with cross module inlining and its own target and flags, was not compiled, and no timing measurement was made.

## Routes tried

1. Read the three functions and the callers: the branches are in the source and the key is per nonce.
2. Compiled the three functions alone with the pinned toolchain at opt level 2 and inspected the assembly: conditional moves, fixed trip count loops only. Also with a stable compiler.
3. Checked the adversary: a co resident capsule is in the model, a network peer is only the gateway which holds the key. No timing resolution was measured.
4. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, plus a compile of three copied functions with the pinned toolchain and inspection of the assembly.
- The real capsule build was not compiled and no timing was measured.
