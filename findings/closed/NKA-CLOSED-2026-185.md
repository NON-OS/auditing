# NKA-CLOSED-2026-185: A memory encryption module derives its key with a timestamp so it cannot decrypt, but the module is never initialised or called

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel security hardening, memory encryption |
| Location | kernel:src/security/hardening/memory_encryption/engine.rs:43-50; kernel:src/security/hardening/memory_encryption/api.rs:35,57-61 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The region key mixes the current millisecond timestamp into its derivation, so decrypting later derives a different key than encrypting did and the data is lost.

## Why it is not a finding

Informational. The observation is true at the commit: derive_region_key puts timestamp_millis into the key info (kernel:src/security/hardening/memory_encryption/engine.rs:43-50), encrypt and decrypt each derive the key again (kernel:src/security/hardening/memory_encryption/api.rs:35,57) and neither stores it, so a decrypt in a later millisecond fails at api.rs:59-61. But nothing calls the module outside re-exports, and its init is never run, so every entry returns NotInitialized (api.rs:25-27,47-49). The boot path calls a different module, src/memory/encryption. The worst effect, if a caller were added, would be lost data, not a leak. It is worth fixing or deleting.

## Routes tried

1. Confirmed the timestamp is in the key derivation and that neither the key nor the timestamp is stored.
2. Searched src/ for callers of protect_sensitive, unprotect_sensitive, encrypt_region and decrypt_region and found only re-exports and a different module with the same names.
3. Checked that engine init is never called, so the module stays uninitialised.
4. Checked the side notes: the old key is zeroed through a copy, the slices are built from caller addresses, and start plus size is unchecked; all are in the same unreachable code.
5. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
