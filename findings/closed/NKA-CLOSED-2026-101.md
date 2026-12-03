# NKA-CLOSED-2026-101: Loader cryptographic self-checks compare a function with itself while the refusal text says a known input is tested

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader crypto self-check |
| Location | kernel:nonos-bootloader/src/security/crypto.rs:25-39; kernel:nonos-bootloader/src/display/boot/refusal/policy.rs:34-35 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The BLAKE3 health check hashes one probe twice and compares the results, and the Ed25519 check only parses the compiled-in public key. The refusal screen says each primitive gave a wrong answer on a known input, which no code computes.

## Why it is not a finding

The observation is true at the commit (kernel:nonos-bootloader/src/security/crypto.rs:27-29 hashes the same probe twice; :35-36 only parses the key). It has no security effect because the real hash and signature checks on the kernel image still run against the embedded release key, and a wrong but deterministic implementation would make them fail, not pass. The case the self-check would catch is a hardware fault or miscompile, not a modelled attacker, and the claims register makes no known-answer claim. It is a robustness and wording note worth fixing: compare against a published test vector or change the refusal text.

## Routes tried

1. Looked for a known-answer test elsewhere in the loader: none found, and there are no unit tests in the loader source.
2. Asked whether the weak check lets a bad image boot: no route found, since the kernel check against the release key fails closed.
3. Checked the claims register for a statement that the loader self-tests with known answers: none.
4. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
