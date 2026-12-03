# NKA-CLOSED-2026-201: The attest capsule's boot proof operation returns a fixed label rather than a measured result

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_attest (boot proof operation) |
| Location | kernel:userland/capsule_attest/src/server/handlers/proof_boot.rs:22-37; kernel:userland/capsule_attest/src/server/handlers/router.rs:264; kernel:userland/capsule_attest/README.md:55-58 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The attest service operation PROOF_BOOT answers with the current time and a fixed label naming the bootloader. It reads no measurement, PCR or verification result, so the reply is the same on any boot.

## Why it is not a finding

The observation is true at the commit: proof_boot.rs:28 holds the fixed label and the only input read is the time. It has no security effect found, because the capsule's own README says the operation returns the string as written in the source and does not read the loader's verdict, and says the kernel's boot attestation record is read elsewhere. No consumer that decides anything on this reply was found, and no row of the claims register rests on it. A reader who took the label as evidence of the boot chain could be misled. It is a naming or content note worth fixing: return the kernel's boot attestation record, or rename the label so it does not read as evidence.

## Routes tried

1. Searched userland outside the attest capsule for consumers of the operation or its label: none found. The shell's attest command was not read in full, so it was not checked whether it prints this operation.
2. Checked the claims register for a claim that relies on this operation: only the generic attested row exists, which does not rest on it.
3. Checked who can call it: any capsule able to message the attest service, with no effect on the system.
4. Checked the published findings for the same item: no match; the published measured-boot item concerns a different code path in the kernel.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
