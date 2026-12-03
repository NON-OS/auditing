# NKA-CLOSED-2026-146: verify_chain links no consecutive tokens and never produces BrokenLink; the module has no caller and is already published

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel capabilities (delegation chains) |
| Location | kernel:src/capabilities/chain/verify_chain.rs:23-39; kernel:src/capabilities/chain/error.rs:23; kernel:src/capabilities/chain/verify_caps.rs:27-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that a capability chain passes verification if each token is individually signed and unexpired, with no link between consecutive tokens, although a broken-link error exists.

## Why it is not a finding

This duplicates NKA-2026-063, which reports that the chain verifiers have no caller. The observation is true at the commit: verification checks emptiness, depth and each token's signature and expiry only (kernel:src/capabilities/chain/verify_chain.rs:23-39), and the broken-link error is declared but never built (kernel:src/capabilities/chain/error.rs:23). The capability checks intersect permissions, so no capability is gained, and no caller exists that treats a passing chain as proof of ancestry. The note is worth fixing, or the module deleted, as the existing finding suggests.

## Routes tried

1. Re-read the chain verifier and the error type: the claim holds.
2. Checked how chains are built: any tokens are accepted by the constructor.
3. Searched for callers outside the chain module: only re-exports.
4. Compared with the existing finding: same unused module.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
