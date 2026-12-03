# NKA-CLOSED-2026-229: Full screen installer accepts key messages from any IPC sender

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | installer capsule (capsule_install) |
| Location | kernel:userland/capsule_install/src/install/full/run.rs:62-70; kernel:userland/capsule_install/src/install/full/input.rs:29-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

On an install boot the full screen installer takes keyboard messages from any sender, never comparing the sender with the input router. The candidate suspected a local capsule could type the confirmation word and trigger a disk erase.

## Why it is not a finding

The observation is true at the commit: the sender is received but never compared (run.rs:65-67) and the parser checks only length and magic (input.rs:29-37), unlike the windowed path, which accepts keys only from the window manager (kernel:userland/app_skeleton/src/runner/inbox/drain.rs:49). It has no security effect on the path the code takes. Full screen mode is active only when no window manager port exists (kernel:userland/capsule_install/src/install/full/active.rs:35-37), and on that install boot init starts only the installer and the platform stages, not apps, the market or Linux guests (kernel:src/userspace/init/supervisor/after_setup.rs:37-45; after_install.rs:32-47). So no unprivileged capsule runs to send the messages. Only an already compromised platform capsule could, and it gains nothing it could not do otherwise except a cheap step to disk erase. Dropping messages from senders other than the input router is a defence in depth fix worth making. Not checked: whether a window manager crash during a desktop session could make full screen mode active while apps run.

## Routes tried

1. Checked the kernel send gate for the installer inbox: it admits any holder of IPC, so the gate does not stop a sender.
2. Checked peer lists: only one prover capsule has one, so they do not stop a sender.
3. Checked who runs when full screen mode is active: only the installer and platform stages, so the stated attacker is not present. This is what ends the chain.
4. Checked the physical keyboard route: whoever has it can already type the word.
5. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
