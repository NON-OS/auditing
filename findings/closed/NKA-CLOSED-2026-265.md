# NKA-CLOSED-2026-265: Key-derived temporaries in the TLS AES-GCM code and the seal crate are dropped without wiping

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_tls (AES-GCM) and nonos_seal |
| Location | kernel:userland/nonos_tls/src/aes_gcm/aes128.rs:41-45; kernel:userland/nonos_tls/src/aes_gcm/gcm.rs:56-98; kernel:userland/nonos_seal/src/seal.rs:38-43,88,115,190-198 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that AES round keys, the GHASH subkey, the counter block, the Poly1305 one-time key and the ChaCha20 block are ordinary stack or heap values that are dropped without being wiped, unlike the equivalents in the secp256k1 crate.

## Why it is not a finding

The observation is true at the commit: the round key struct has no Drop (kernel:userland/nonos_tls/src/aes_gcm/aes128.rs:41-43), the setup values are returned by value and dropped unwiped (kernel:userland/nonos_tls/src/aes_gcm/gcm.rs:56-74), and the seal crate wipes only its long-term key on drop while the one-time key and the ChaCha20 block stay on the stack (kernel:userland/nonos_seal/src/seal.rs:38-43,190-198). It has no security effect on its own, because reading the leftover bytes needs a second bug that discloses stack or heap memory of the same capsule, and none was found or claimed. The leftovers are worth no more than the key they came from, and the callers' own copies of the key are not wiped either. No claim in the claims register covers these temporaries. It is a hardening note worth fixing with a wipe on drop and the same helper the secp256k1 crate uses.

## Routes tried

1. Looked for a disclosure path for the leftover bytes: none found; slices are bounds-checked and no copy of uninitialised memory is visible.
2. Checked the claims register for a stated wipe claim about these values: none found by search; not every row was read.
3. Assessed the value of the leftovers: equal to the key itself for one connection or one nonce, so nothing extra.
4. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
