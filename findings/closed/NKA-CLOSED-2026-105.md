# NKA-CLOSED-2026-105: TPM locality is not released and the command buffer is not set idle when a command step fails

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader TPM memory-mapped driver |
| Location | kernel:nonos-bootloader/src/hardware/tpm/commands/pcr.rs:28-40; kernel:nonos-bootloader/src/hardware/tpm/state/locality.rs:65-76; kernel:nonos-bootloader/src/hardware/tpm/commands/crb_receive.rs:48-88 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Every TPM command helper requests locality, then uses the question-mark operator on send and receive before releasing it, so a timeout or bad response leaves locality 0 held and the buffer not idle.

## Why it is not a finding

The early-return pattern is true at the commit (kernel:nonos-bootloader/src/hardware/tpm/commands/pcr.rs:28, 37, 39, 40). It has no security effect because nothing in the boot path calls these command functions: only the init and availability helpers are used outside the driver directory, and measurement and the rollback floor use the firmware TCG2 protocol instead. Even if called, the bootloader is the only software agent before exit from boot services, so a held locality 0 gives no one a privilege. Only a faulty or hostile TPM could trigger the error paths, and the worst effect is a stuck locality during boot. It is a code-quality note: release on drop, or remove the unused functions.

## Routes tried

1. Read the error paths in the PCR, NV read and receive code: the claim holds as code.
2. Searched for callers of each helper outside the driver directory: none.
3. Checked which TPM path the boot uses for measurement and the rollback floor: the firmware TCG2 modules, not this driver.
4. Asked whether a held locality helps another agent before boot services exit: no other agent exists.
5. Checked the published findings for a duplicate: the measured-boot and rollback findings concern a different path.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
