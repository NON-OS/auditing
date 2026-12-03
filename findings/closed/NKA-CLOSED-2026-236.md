# NKA-CLOSED-2026-236: Alpine index signature check accepts a SHA-1 entry beside SHA-256

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule package installer (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/install/auth/signature.rs:45-63; kernel:userland/capsule_linux/src/linux/install/auth/package.rs:39 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The installer accepts an Alpine index signature entry that is verified over a SHA-1 hash as well as the SHA-256 one, and any one verifying entry is enough. The candidate suspected the weaker hash could be used to forge an index.

## Why it is not a finding

The observation is true at the commit: the check maps the SHA-1 entry name to hash id 3 and accepts when any entry verifies (signature.rs:45-63), and the package control section is bound by SHA-1 too (package.rs:39). It has no practical security effect. A signature must verify under one of three pinned distribution keys (kernel:userland/capsule_linux/src/linux/install/auth/keys.rs:24-54) that the attacker does not hold. Forging needs a SHA-1 second preimage on bytes the key holder built and signed, or a chosen prefix collision that the attacker cannot arrange because the attacker does not choose the signed index. The behaviour matches the Alpine version 2 index format. Preferring the SHA-256 entry when present and dropping SHA-1 once the distribution stops using it is a hardening note worth following. The padding check of the RSA verifier was not read and is outside this case.

## Routes tried

1. Traced the code as claimed: true.
2. Checked what is covered by the signature: the compressed index bytes as built by the key holder, which the attacker does not choose.
3. Checked key names: only the three pinned names resolve.
4. Checked the package side: the same format limit applies.
5. Checked upstream parity: the Alpine format accepts the SHA-1 entry as well.
6. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
