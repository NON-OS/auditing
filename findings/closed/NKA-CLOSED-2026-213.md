# NKA-CLOSED-2026-213: Desktop shell open-with request lets any sender steer a viewer app to any absolute path

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | desktop shell capsule |
| Location | kernel:userland/capsule_desktop_shell/src/server/handlers/open_with.rs:26-62 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Any process able to message the desktop shell can send the open-with request and make one of the file-opening apps open an absolute path of the sender's choice, which was suspected to let the sender read or affect files it could not reach itself.

## Why it is not a finding

The observation is true at the commit: the handler has no sender check, and only requires the service to be a file-opening app and the path to be UTF-8 starting with a slash (open_with.rs:40-62). It has no security effect found because the path goes only to the app named, which opens it with its own rights, and the shared guarded trees are refused to those apps by the file service (kernel:userland/capsule_vfs/src/server/fs_gate/guard.rs:17-39). Nothing returns file content to the sender, since the reply is only a status (open_with.rs:58-62). The visible result is a file the viewer could already read appearing on the person's screen, which is a nuisance, not a gain for the sender. Restricting the sender or showing its name in the opened window would be a worthwhile hardening change.

## Routes tried

1. Tried a protected path under the Linux trees: the file service serves them only to one capsule that is not a viewer, so the example is refused.
2. Looked for any reply that carries file content back to the sender: none, status only.
3. Checked whether the open could overwrite unsaved work in the editor: it opens a new document unless the front one is blank and clean.
4. Checked which apps can be started this way: four viewers and editors only. The image, audio and video viewers were not traced line by line.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
