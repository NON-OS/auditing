# NKA-CLOSED-2026-187: The MDS buffer clear runs only on first entry to user mode, which the project already documents

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel speculation mitigations |
| Location | kernel:src/security/hardening/spectre_mitigations/mds.rs:18-32; kernel:src/process/userspace/transitions.rs:33; kernel:src/arch/x86_64/asm/syscall.S:155 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

On parts affected by MDS, the VERW buffer clear runs only on the first jump to user mode and not on syscall return or later returns, while the boot log prints that MDS clear is on.

## Why it is not a finding

Informational. The observation is true at the commit: the only VERW is in mds_clear (kernel:src/security/hardening/spectre_mitigations/mds.rs:18-32), its only caller path ends at kernel:src/process/userspace/transitions.rs:33 on first entry, and the sysretq at kernel:src/arch/x86_64/asm/syscall.S:155 has no VERW before it. But the project's release notes in docs/release/0.9.2-security-limits.md already state that VERW on exit, IBPB on context switch, the L1D flush and KPTI are not in effect, and the comment in kernel:src/security/hardening/spectre_mitigations/enable.rs says the flag records CPU support only. So the release does not claim this protection, and no sampling attack was shown. The boot log line MDS Clear: true is a misleading report and should say supported but not in effect, or VERW should run before every return to user mode.

## Routes tried

1. Searched src/ and the assembly files for VERW and found only the one in mds_clear.
2. Traced the callers of mds_clear and found a single call on first entry to user mode.
3. Looked for another mitigation that would cover it (KPTI, L1D flush, IBPB) and found none.
4. Compared against the release notes and code comments and found the limitation documented.
5. Noted the boot log wording disagrees with the file's own rule about what a flag means.
6. No hardware test was run and no exploit was shown.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
