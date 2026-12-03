# NKA-CLOSED-2026-100: Bootloader status messages and the stored boot configuration claim more than the code does

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader boot screen and configuration |
| Location | kernel:nonos-bootloader/src/boot/uefi/init.rs:36; kernel:nonos-bootloader/src/boot/shell/launch.rs:40-44; kernel:nonos-bootloader/src/boot/uefi/screen.rs:37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Several bootloader messages and modules say more than the code does: the NVRAM boot configuration is read and then dropped, 'boot.toml loaded' and 'ACPI/PCI parsed' are printed without a check, and the shell launcher returns success without starting anything.

## Why it is not a finding

All three observations are true at the commit. The configuration is parsed into `_config` and dropped (kernel:nonos-bootloader/src/boot/uefi/init.rs:36) and no code reads it, so writing the NVRAM variables changes nothing. The shell stub stalls and returns success without loading an image (kernel:nonos-bootloader/src/boot/shell/launch.rs:40-44), which is the more restrictive direction. The unconditional messages are display text only. No claim in the audit claims register depends on them. No party gains anything. It is a code-quality note: gate the messages on real results and remove or tighten the unused configuration loader.

## Routes tried

1. Asked whether an NVRAM value could weaken policy: no reader of the configuration exists.
2. Asked whether the NVRAM parsers could corrupt memory: they read into fixed buffers and an oversize variable gives an error.
3. Asked whether the shell path could run unsigned code: the stub starts nothing.
4. Checked whether any claim in the claims register depends on these messages: none does.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
