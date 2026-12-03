# NKA-CLOSED-2026-142: UEFI signature list parser trusts header_size and could panic, but the UEFI module has no user

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 UEFI module, signature parsing |
| Location | kernel:src/arch/x86_64/uefi/signature/parse_core.rs:41-70; kernel:src/arch/x86_64/uefi/manager/security.rs:29-36 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said parse_signature_lists uses the header_size field of a db or dbx list unchecked as a slice length and in a subtraction, so a crafted list would make the parser panic.

## Why it is not a finding

The observation is true at the commit. header_size is read at kernel:src/arch/x86_64/uefi/signature/parse_core.rs:41-46 and never bounded (the checks at :53-61 cover list_size, sig_size and total length), it is used as a slice bound at :62-65 and in a subtraction at :69-70, which would panic with overflow checks on (kernel:Cargo.toml:1633,1641). The failure is a panic, not an out-of-bounds read. It has no security effect because the whole kernel UEFI module has no user outside itself: it is only declared at kernel:src/arch/x86_64/mod.rs:49, and parse_signature_lists is called only from kernel:src/arch/x86_64/uefi/manager/security.rs:31,36, which nothing reaches. If it were wired in, the data would come from the firmware variable store, writable only by the key holder, anyone while the platform is in setup mode, or the firmware, which the threat model already trusts at boot. It is a robustness note worth fixing: bound header_size and use checked subtraction, or delete the module.

## Routes tried

1. Read the parser and confirmed the missing bound and the underflow.
2. Searched for callers of parse_signature_lists and for any use of the uefi module outside itself: none.
3. Checked that the module would need an initialised manager first, and that nothing initialises it.
4. Checked for a duplicate: no published finding covers this module.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
