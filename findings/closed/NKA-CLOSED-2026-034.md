# NKA-CLOSED-2026-034: Address-space lookup failure falls back to 0 in the capability resolver

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel capability resolver |
| Location | kernel:src/syscall/contract/capability.rs:38-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Capability::resolve uses 0 as the current ASID when the lookup fails, so a token carrying subject_asid 0 would pass the ASID binding for a process whose lookup fails, weakening the binding to no address space found.

## Why it is not a finding

The resolver only ever compares the caller's own token, read from its own process control block (kernel:src/process/core/pcb_ops.rs:28-38), with the caller's own ASID. A capsule cannot supply a token argument. Tokens are minted with the same fallback (kernel:src/process/caps/mod.rs:63-70, kernel:src/process/caps/mint.rs:34-50), so a thread with no address-space entry has 0 at both mint and check and passes only for its own group's permission bits. After an exit race the lookup returns 0 while the token holds its real non-zero ASID, so the check refuses.

## Routes tried

1. Traced where the token in the check comes from: the current process's own authority, with no caller-supplied token on the syscall path (kernel:src/syscall/contract/dispatch.rs:32).
2. Traced where subject_asid is assigned: mint uses binding(), which uses the same unwrap_or(0) fallback; the token is re-minted after the address space exists (kernel:src/process/caps/mod.rs:101-110).
3. Looked for other tokens with subject_asid 0 (kernel:src/capabilities/token/create.rs:40,66 and kernel:src/capabilities/token/types/construct.rs:33,51): none traced as installed process authority.
4. Checked the exit race: the result is a refusal, not a pass.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: informational. With the fallback, the ASID binding adds no extra check for pids without an address-space entry. Fix direction is to use the group leader's ASID on both sides or to refuse when the lookup fails.
