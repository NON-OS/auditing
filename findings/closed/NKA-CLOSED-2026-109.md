# NKA-CLOSED-2026-109: Platform Key probe treats a buffer-too-small answer as missing, a duplicate of an existing finding

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos-bootloader (boot security check) |
| Location | kernel:nonos-bootloader/src/security/check/secure_boot.rs:44-61 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the Platform Key check reads the variable into a fixed 2048 byte buffer and treats any error, including buffer too small, as a missing key, unlike the signature database probe.

## Why it is not a finding

This is the same bug as NKA-2026-048, which covers a Platform Key larger than 2048 bytes being treated as missing. The function, the lines (kernel:nonos-bootloader/src/security/check/secure_boot.rs:44-61), the contrast with the database probe and the effect all match. The effect is a refusal to boot in the strict modes, which fails closed, and changing the Platform Key needs Setup Mode or the platform owner, so no attacker capability is gained.

## Routes tried

1. Looked for a retry or a buffer-too-small arm in the probe: none.
2. Compared with the existing finding: same function and same lines.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
