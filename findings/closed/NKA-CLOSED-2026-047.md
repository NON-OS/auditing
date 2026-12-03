# NKA-CLOSED-2026-047: Package consent dialog wording for an unknown tier cannot be reached because the kernel only emits tiers 1 and 2

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | desktop shell package consent dialog |
| Location | kernel:userland/capsule_desktop_shell/src/render/pkg_consent.rs:33; kernel:userland/capsule_desktop_shell/src/installer_client/pkg_decode.rs:40-43 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The desktop shell's consent dialog shows the stronger wording "NONOS-enrolled" for every tier byte other than 2, and the decoder does not check the byte, so an unexpected tier value in the installer reply would be shown as the more trusted label.

## Why it is not a finding

The code statement is true (kernel:userland/capsule_desktop_shell/src/render/pkg_consent.rs:33; kernel:userland/capsule_desktop_shell/src/installer_client/pkg_decode.rs:42), but the precondition, a tier byte outside 1 and 2, cannot hold. The only producer is the kernel's verify syscall, which writes the tier from an exhaustive two-variant match: Enrolled becomes 1 and Publisher becomes 2 (kernel:src/syscall/microkernel/capsule_verify/summary.rs:36-39). The installer copies the kernel's summary unchanged, and a package that fails verification gets an error status and no summary.

## Routes tried

1. Package content choosing the tier: no. The tier is classified by the kernel from the verified namespace, not read from the package (kernel:src/syscall/microkernel/capsule_verify/verify.rs:76-78).
2. Forged installer reply: needs a party answering the shell's lookup of the installer service. Whether service names are reserved was not traced here. A party able to do this could also forge the capability list, slug and digest, which matter more than the tier label.
3. Future tiers: a third Tier variant would force the match in kernel:src/syscall/microkernel/capsule_verify/summary.rs:36 to change, and the shell would then show "NONOS-enrolled" for it. That is a maintenance hazard and not a present defect.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Traced the tier byte from the kernel summary through the installer handlers (kernel:userland/capsule_installer/src/server/handlers/pkg_query.rs:48-58) to the shell decoder.
- Hardening note only: have decode_summary return None for a tier outside 1 and 2 and match both values explicitly in the dialog.
