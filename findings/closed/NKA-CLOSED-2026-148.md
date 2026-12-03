# NKA-CLOSED-2026-148: Capability revocation helper revoke_all_for_owner removes the owner's revocations instead of adding them

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capability token revocation |
| Location | kernel:src/capabilities/token/revocation.rs:42-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The function revoke_all_for_owner is meant to revoke every token of an owner, but it keeps only the revoked pairs whose owner differs from the argument and stores that set back, so it deletes that owner's revocations.

## Why it is not a finding

The observation is true at the commit. The revoked set holds (owner, nonce) pairs only (kernel:src/capabilities/token/revocation.rs:22), and revoke_all_for_owner filters out the pairs of the given owner (kernel:src/capabilities/token/revocation.rs:43-45), so a call would make revoked tokens of that owner valid again at kernel:src/capabilities/token/validate.rs:22. It has no security effect at this commit because nothing calls it: the only references are the re-exports at kernel:src/capabilities/token/mod.rs:32 and kernel:src/capabilities/mod.rs:68, and the syscall capability module imports only revoke_token. No syscall, capsule, device or boot path can reach it, and the other revocation functions do not use it. It is a code-quality note worth fixing: delete it or implement it as a per-owner epoch before any caller is added.

## Routes tried

1. Checked that the code does what the claim says: yes, the filter at lines 43-45 drops the owner's entries.
2. Searched the whole tree for callers: only the definition, the re-exports and the project's own unreachable-function baseline list it.
3. Checked whether revoke_token, is_revoked or clear_revocations depend on it: they do not.
4. Checked the published findings and private findings by content for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
