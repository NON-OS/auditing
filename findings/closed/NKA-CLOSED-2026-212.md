# NKA-CLOSED-2026-212: Crypto capsule Ed25519 verify op uses the non-strict verify call

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | crypto capsule (userland/capsule_crypto) |
| Location | kernel:userland/capsule_crypto/src/server/handlers/ed25519_verify.rs:57-66 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The Ed25519 verify handler calls the library's ordinary verify, not the strict variant, so a small-order public key supplied by the caller can make a signature verify for many messages. The candidate suspected a caller might treat a successful verify as proof that a trusted key signed.

## Why it is not a finding

The observation is true at the commit: the handler parses the caller-supplied key and calls verify at ed25519_verify.rs:57-66, which in this library version does not reject small-order keys. It has no security effect because the op only returns a status for a key, signature and message that the same caller supplied, so a party who can choose the key could already sign with an ordinary key and gains nothing from a weak one. No in-tree caller sends this op: the market capsule named in the handler header verifies with its own library against pinned keys (kernel:userland/capsule_market/src/verify/crypto.rs:17,35-40), and the TLS and anonymous network capsules use other ops. The non-canonical R part of the claim is overstated, since the library compares the canonical encoding. Using the strict verify call and correcting the header comment is a worthwhile hardening change.

## Routes tried

1. Read the handler and confirmed it uses verify and not verify_strict (ed25519_verify.rs:57-66), with library version 2.2.0 in the capsule lock file.
2. Searched all userland Rust for senders of this op and found none outside the crypto capsule and its proofs; checked how the market capsule actually verifies.
3. Checked whether a non-canonical R or non-canonical s would verify: the library rejects these, so that part does not hold.
4. Checked whether a weak key gives any caller more power: the key is chosen by the same caller, so no.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
