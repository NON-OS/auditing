# NKA-CLOSED-2026-112: Threshold-signing tool lets a participant's nonces be reused, which would let a coordinator recover that participant's share

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader threshold-sign tool |
| Location | kernel:nonos-bootloader/tools/threshold-sign/src/frost.rs:332-374; kernel:nonos-bootloader/tools/threshold-sign/src/bin/round2.rs:80-102 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

round2_sign does not bind the nonces to one signing package and the tool does not consume the nonces file, so three rounds on one nonce pair under different packages give three equations from which a coordinator could solve for the secret share.

## Why it is not a finding

The weakness is true at the commit: kernel:nonos-bootloader/tools/threshold-sign/src/frost.rs:332-374 keeps no used-nonce state and the tool only prints a reminder to delete the file (round2.rs:95-100). It has no security effect on NØNOS as shipped because nothing in the bootloader or kernel checks this tool's signatures, which its own README says, and nothing in the source tree or build files uses it. The party that could exploit it is a signing coordinator who persuades a participant to run round two three or more times on one file in an offline ceremony. It is a tooling hardening note worth fixing: consume the nonces file and write key material with restrictive permissions.

## Routes tried

1. Looked for a check that blocks nonce reuse in the signing function and the command: none.
2. Asked whether any verifier in the boot chain accepts this scheme's signatures: none does.
3. Searched the bootloader source, scripts and CI files for users of the tool: none.
4. Placed the attacker against the threat model: an offline ceremony coordinator, outside the modelled adversaries.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
