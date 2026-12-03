# NKA-CLOSED-2026-252: Copies of the Wi-Fi passphrase may stay on the Settings stack after it is moved into the join request, but nobody can read them without a second bug

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_settings Wi-Fi join (settings/state/wifi) |
| Location | kernel:userland/capsule_settings/src/settings/state/wifi/join.rs:62-69; kernel:userland/capsule_settings/src/settings/state/wifi/answer.rs:38; kernel:userland/capsule_settings/src/settings/state/wifi/secret.rs:38-46; kernel:userland/capsule_settings/src/settings/state/wifi/pass.rs:30-44; kernel:userland/capsule_settings/src/settings/state/edit_buffer.rs:21-25 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The Wi-Fi passphrase is moved by value into the background join request, so unwiped stack copies remain, and the comments promise a wipe that only covers the final owner.

## Why it is not a finding

The residue is plausible from the code shape, but no party can read it. join_now builds the Secret and wipes the panel buffer, then moves the Secret into the request (kernel:userland/capsule_settings/src/settings/state/wifi/join.rs:63-69), and a move is a memory copy that does not wipe the source slot. Only the final owner's Drop wipes (kernel:userland/capsule_settings/src/settings/state/wifi/secret.rs:40-44), and EditBuffer is Copy, so by value copies escape clear_passphrase. Whether the optimiser builds in place was not checked. But reading the residue needs a memory disclosure bug in Settings or an isolation bug, and neither is part of the claim. The kernel zeroes a frame when it is freed (kernel:src/memory/frame_alloc/manager/alloc.rs:33-34), so residue does not cross to a later owner of the frame. The passphrase is also sent on to the Wi-Fi driver and the credential store over IPC by design, so more copies exist by necessity. The effect is key hygiene only.

## Routes tried

1. Followed the passphrase from the edit buffer through Secret and the request box: moves leave unwiped source slots, as claimed. No disassembly was done, so elision of the moves was not checked.
2. Checked whether another capsule could read freed frames of Settings: the kernel zeroes every frame on free.
3. Checked whether a different process could read the live memory of Settings: needs a kernel isolation bug or a debug grant, which the claim does not include.
4. Duplicate check: a similar hygiene note exists for a different component, and no published entry matches.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
