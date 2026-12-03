# NKA-CLOSED-2026-144: MultiSigToken threshold and signer list are not covered by the signature material; the module has no caller and is already published

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel capabilities (multisig tokens) |
| Location | kernel:src/capabilities/multisig/token_type.rs:28-30; kernel:src/capabilities/multisig/material.rs:22-30; kernel:src/capabilities/multisig/verify.rs:39-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the threshold and the authorized signer list of a multi-signature token are public fields that the signed material does not cover, so a holder could lower the threshold without invalidating any signature.

## Why it is not a finding

This duplicates NKA-2026-063, which reports that the delegation, multisig, resource-token and chain verifiers have no caller. The design defect is true at the commit: the signed material holds only the signer id, owner, capability bits, nonce and expiry (kernel:src/capabilities/multisig/material.rs:22-30), the threshold and signer list are public (kernel:src/capabilities/multisig/token_type.rs:28-29), and verification compares the count of valid signatures with the token's own threshold (kernel:src/capabilities/multisig/verify.rs:39-47). But no syscall, capsule or kernel path builds or verifies such a token, so no party can present a modified one. The note adds detail to the existing finding and is worth fixing or deleting along with the module.

## Routes tried

1. Re-read the signed material, the field visibility and the verifier: the claim holds in the module.
2. Searched src, the bootloader and userland for callers outside the module: only re-exports, so no reachable verify call.
3. Compared with the existing finding: same unused module.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
