# NKA-CLOSED-2026-220: Wi-Fi session keys left unwiped in iwlwifi command arrays

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel Wi-Fi driver capsule (userland/capsule_driver_iwlwifi) |
| Location | kernel:userland/capsule_driver_iwlwifi/src/firmware/gen3/station/key.rs:76-80 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The key material is held in a type that wipes on drop, but the add-key command builder returns a plain array with the key in it that is passed on and never wiped, and the key is also copied into the command buffer, leaving extra key copies in memory.

## Why it is not a finding

The observation is true at the commit: add_key returns a plain array holding the key (key.rs:76-80), the callers pass it to the firmware command and drop it unwiped, and nothing zeroes the command buffer afterwards. It has no security effect found because only a reader of this capsule's own memory or its own DMA control region could see those copies, which means the kernel, the capsule itself, or the Wi-Fi device that is given the key on purpose. The capsule also keeps the same key live in its station state for the whole association. The code does not match the project's own wording that the command copy is wiped once the chip has it (kernel:userland/nonos_wifi_core/src/key.rs:46-48), so wiping the array and the command buffer would be a worthwhile hygiene fix.

## Routes tried

1. Looked for any wipe after the firmware command in the gen3 code: none found.
2. Checked whether the command buffer copy is overwritten: only by later commands at the same offset.
3. Checked who could read the residue: the control region is the capsule's own DMA grant, and no other reader was shown. This was not traced in the broker.
4. Checked the station's own wipe on drop and on deassociate, which exist.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
