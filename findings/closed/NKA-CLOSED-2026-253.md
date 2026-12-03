# NKA-CLOSED-2026-253: First-boot setup wizard feeds any received keyboard message to its screens without checking the sender

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Setup wizard capsule |
| Location | kernel:userland/capsule_setup_wizard/src/server/runner.rs:37-51 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The wizard stores the kernel-stamped sender of each message but never uses it, so a less-trusted capsule that could send a keyboard-event message would drive the setup steps, including the lock passphrase.

## Why it is not a finding

The missing sender check is true at the commit (runner.rs:37-51 and kernel:userland/capsule_setup_wizard/src/protocol.rs:27-48), and the kernel send gate would admit an ordinary IPC holder (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-50). What stops the stated attack is who is running. Init spawns drivers, network, the desktop core and then setup (kernel:src/userspace/init/entry.rs:31-36, kernel:src/userspace/init/spawn_plan/wizard_plan.rs:27-39), the app step spawns nothing (kernel:src/userspace/init/spawn_plan/app_orchestrator.rs:22-26), and apps, the market and the rest of the desktop start only after setup has ended (kernel:src/userspace/init/spawn_plan/wizard_plan.rs:41-55, kernel:src/userspace/init/supervisor/after_setup.rs:28-47). So no less-trusted capsule exists while the wizard reads its inbox. The only possible senders are kernel-baked capsules, which already hold more authority in their own areas, and a hostile one would need a prior compromise. It is defence in depth: accept deliveries only from the input router, with a test.

## Routes tried

1. Traced which capsules are alive during setup and found only baked-in system capsules. This stops the stated adversary.
2. Read the kernel send gate. It does not stop an IPC holder, so the missing check at the receiver is real.
3. Checked the recovery profile. Setup is skipped, so there is nothing to inject into.
4. Looked at whether a later path could spawn a user capsule during setup. No caller was found among the pre-setup spawns, but this was not traced exhaustively.
5. Checked the list of published findings. A related item about enrolment is a different bug.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
