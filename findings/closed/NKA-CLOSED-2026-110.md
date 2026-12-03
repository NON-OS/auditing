# NKA-CLOSED-2026-110: The bootloader capsule validator slices a 32-byte header at offset 12 to 44 and would panic

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader capsule verification module |
| Location | kernel:nonos-bootloader/src/verify/capsule/validate.rs:29-35, 58-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

validate_capsule takes a 32-byte header and then reads the hash field at header[12..44], which runs past the slice and panics for every version-1 capsule of 96 bytes or more, before any hash or signature check.

## Why it is not a finding

The slice error is true at the commit (kernel:nonos-bootloader/src/verify/capsule/validate.rs:29, 35 make a 32-byte header and :58 slices it to 44). It has no security effect because nothing in the shipped bootloader calls the function: a search of the whole repository finds no caller outside the module, and the boot path uses the separate kernel_verify module. If it were wired in, every path through it ends in a panic or a non-valid status, so it would refuse, not accept. It is a code-quality note worth fixing: delete the unused module or size the header to the fields read.

## Routes tried

1. Looked for a check that stops the panic: none, the earlier checks only bound the length to 96.
2. Searched the whole repository for callers of the validator and its loader wrapper: none outside the module.
3. Checked build features: none gates a caller into the module.
4. Asked whether a bypass exists if it were wired: every path panics or returns a non-valid status.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
