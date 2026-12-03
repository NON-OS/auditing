# NKA-CLOSED-2026-111: An unused second TPM module in the bootloader would accept an unsigned quote and has vacuous response checks

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader unused TPM module |
| Location | kernel:nonos-bootloader/src/tpm/security/attestation.rs:46-59; kernel:nonos-bootloader/src/tpm/hardware/command.rs:16-30 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The src/tpm module's verify_quote accepts a quote whose digest equals the nonce without checking a signature, its response length checks can never fire, get_random can return zeros, and compute_hash can panic on long input.

## Why it is not a finding

The code facts are true at the commit (kernel:nonos-bootloader/src/tpm/security/attestation.rs:47-58 checks only a magic value and the digest against the nonce, and never reads the signature). It has no security effect because the module has no caller: a search of the repository finds no use outside the module, and the live TPM code is the separate security tpm modules. No party can reach it and no trust decision rests on it. It is a code-quality note worth fixing: delete the module, or verify the signature, response code and lengths before any use.

## Routes tried

1. Searched the whole repository for users of the module's types and functions: none outside the module.
2. Checked build features: none gates a caller into it.
3. Asked whether the live path relies on any check here: it does not import these types.
4. Compared the live TPM stack: not done, outside this candidate.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
