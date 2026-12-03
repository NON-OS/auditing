# NKA-CLOSED-2026-099: Boot entropy seed is also copied into the nonce of a boot attestation quote that is never used

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader attestation |
| Location | kernel:nonos-bootloader/src/boot/prepare/attestation.rs:21-31 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The 32-byte seed handed to the kernel to seed its random generator is also copied into the nonce of the boot attestation quote. A nonce is normally a public value, so any later path that stored or sent the quote would reveal the seed.

## Why it is not a finding

The observation is true at the commit: the seed is copied into the nonce (kernel:nonos-bootloader/src/boot/prepare/attestation.rs:23-25) and the same seed goes on to the handoff (kernel:nonos-bootloader/src/boot/prepare/run.rs:48-50). It has no security effect because the quote is bound to an unused local (`_quote`, run.rs:50), is not logged, stored in a static, measured, serialised or sent, and the generator only builds a struct. No capsule, syscall, device, network peer or boot media input can read it, so nobody gains anything. It is a key-separation hygiene note worth fixing: derive the nonce separately or drop the unused quote.

## Routes tried

1. Looked for the quote being stored in a static or written to an audit log: none found.
2. Looked for the quote being serialised, logged or passed to the handoff: none found; the handoff receives the seed, not the quote.
3. Checked residual copies on the loader stack: the seed and entropy buffer already exist in the same frames without zeroing, so the quote adds no exposure.
4. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
