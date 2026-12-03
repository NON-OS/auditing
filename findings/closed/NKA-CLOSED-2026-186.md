# NKA-CLOSED-2026-186: A sensitive data container uses zeroed memory and wipes only the value header, but it has no user

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel security hardening, memory sanitization |
| Location | kernel:src/security/hardening/memory_sanitization/containers.rs:42-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

SensitiveData into_inner replaces the field with mem::zeroed for any type, and its Drop wipes only the inline bytes of the value, which for a Vec or String is the header and not the secret bytes.

## Why it is not a finding

Informational. The observation is true at the commit: into_inner swaps in core::mem::zeroed::<T>() with no bound on T (kernel:src/security/hardening/memory_sanitization/containers.rs:42-46), which is undefined behaviour for types such as Vec or Box, and Drop wipes size_of::<T>() bytes at the inline value (containers.rs:49-56), not heap contents. But the type is never constructed anywhere in src/; the only mentions are re-exports. No attacker can reach it and nothing is gained. It is a code-quality defect worth fixing or deleting.

## Routes tried

1. Re-read into_inner and Drop and confirmed the zeroed value and the header-only wipe.
2. Searched src/ for SensitiveData and found only re-exports, no construction.
3. Looked at the neighbouring SecureString, which wipes only its used length; it also has no user.
4. No Miri run was done; the undefined behaviour statements come from Rust validity rules.
5. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
