# NKA-CLOSED-2026-179: The memory proof hash is a non cryptographic 64 bit mix over metadata, and a sealed capsule never verifies, but nothing uses the subsystem

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory proof subsystem |
| Location | kernel:src/memory/proof/manager/helpers.rs:21-40; kernel:src/memory/proof/manager/hash.rs:24-45; kernel:src/memory/proof/manager/capsule.rs:58-64; kernel:src/memory/proof/manager/verify.rs:25-27 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that the memory proof code presents integrity hashes and access values, but its blake3_hash is not BLAKE3, it hashes only region metadata and not memory contents, and a sealed capsule fails its own verification because the salts differ.

## Why it is not a finding

Every code fact is true at the commit. It has no security effect because nothing gates on it. The capsule and verify functions have no caller outside src/memory/proof, and proof::init is never called, so the boot capsules of kernel:src/memory/proof/manager/api.rs:25-62 are never created. The only outside users insert audit records that nothing checks. The claims register in the audit repository has no claim that names memory proofs or capsule integrity hashes, and no kernel document naming the subsystem was found, so there is no claim to compare against. It is worth renaming the hash or deleting the subsystem, and using the same salt in seal and verify if it is kept.

## Routes tried

1. Checked the hash facts: a 64 bit state, metadata only input, nonce dropped silently on error.
2. Searched for callers of the verify, unseal, create and seal functions outside the module: none. Searched for the init function: never called.
3. Searched the claims register and the kernel docs for a matching claim: none found.
4. Compared with the published findings list: nothing matches. The related candidate k075-c1 is a different defect in the same module.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
