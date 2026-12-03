# NKA-CLOSED-2026-189: A post-quantum key type derives Debug and is not wiped on drop, but nothing creates one

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel post-quantum key vault |
| Location | kernel:src/security/quantum/pqc/types.rs:32-41; kernel:src/security/quantum/pqc/vault.rs:28-58 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

QuantumKey derives Debug over a secret byte vector and has no zeroising drop, so logging it would print the secret and freeing it would leave the bytes in the heap.

## Why it is not a finding

Informational. The observation is true at the commit: QuantumKey has derive(Debug) and a public secret Vec<u8> (kernel:src/security/quantum/pqc/types.rs:32-41), and nothing under src/security/quantum wipes it. But no code outside that module builds a QuantumKey, a vault or the engine; the only hits are glob re-exports in kernel:src/security/mod.rs, and nothing inside the module formats a key. No party can reach it, and nothing is gained today. A hand written Debug, a zeroising wrapper and a private field would be a worthwhile hardening step.

## Routes tried

1. Confirmed the derive and the public field.
2. Found the only constructor and traced its callers to the unused engine.
3. Searched src/ outside the module for the engine, vault and key types and found none.
4. Checked that nothing in the module formats a key; the log lines print the key id only.
5. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
