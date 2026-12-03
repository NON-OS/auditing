# NKA-CLOSED-2026-017: Boot TPM response-length guard tests the caller buffer, but an empty answer still cannot make the counter self-test pass

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | boot-time TPM counter self-test (TCG2 command submission) |
| Location | kernel:nonos-bootloader/src/security/tpm_extend/tcg2.rs:98-102; kernel:nonos-bootloader/src/security/tpm_nv/read.rs:31-33; kernel:nonos-bootloader/src/security/tpm_nv/selftest.rs:36-43 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The TCG2 command helper is meant to refuse a response shorter than a TPM header, but it tests the length of the caller buffer, so a truncated or empty TPM answer might read as success in the NV counter self-test and report a working counter.

## Why it is not a finding

The guard at kernel:nonos-bootloader/src/security/tpm_extend/tcg2.rs:98 does test the caller buffer and never fires, and the define and increment helpers would each accept an empty answer. But the self-test can only return Ok through nv_read_counter, and kernel:nonos-bootloader/src/security/tpm_nv/read.rs:31 refuses any answer whose stated size is below 24, so an empty answer makes the self-test fail, not pass. The result only sets a boot menu label (kernel:nonos-bootloader/src/bootmenu/platform.rs:46), and no boot decision uses it. The rollback-floor path bounds the size separately. The dead guard is a hygiene gap only.

## Routes tried

1. Traced every Ok path of the counter self-test: all end in nv_read_counter, which requires a stated size of at least 24.
2. Traced the use of the self-test result: it feeds a menu label only.
3. Listed every caller of the command helper: the rollback-floor path bounds the returned size, and define and increment are reached only from the self-test.
4. Checked the published findings for the same function: none covers it.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
