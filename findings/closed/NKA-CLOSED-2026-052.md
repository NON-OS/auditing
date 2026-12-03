# NKA-CLOSED-2026-052: The HDA driver serves any sender but the kernel admits only the audio server to its inbox

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | HDA audio driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_hda/src/server/runner/run.rs:62-66; kernel:src/services/registry/held_table.rs:48-49 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The HDA driver's request loop dispatches operations from any sender with no identity check, so a process allowed to message it could play a tone over another client's stream, stop it or interleave PCM data.

## Why it is not a finding

The driver has no sender filter (kernel:userland/capsule_driver_hda/src/server/runner/run.rs:62-66), but the kernel holds driver.hda0 to the owner of audio.server (kernel:src/services/registry/held_table.rs:49) and refuses any other caller at endpoint_admits (kernel:src/services/registry/held_gate.rs:31-40) on the name route (kernel:src/services/registry/peers_check.rs:54-61) and the pid route (kernel:src/services/registry/peers_inbox.rs:29-34). The claimed interference between clients has no second client, because the driver has one admitted caller.

## Routes tried

1. Driver side: confirmed the loop has no sender filter. True, but not the gate.
2. Kernel held list for driver.hda0: present, naming only audio.server. Stopped.
3. Reply-endpoint and by-pid bypass: closed by the check over every endpoint the process serves.
4. Name squatting audio.server: only a short list of net names can be registered at run time (kernel:src/services/registry/reserved.rs:32-37). Stopped.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- No boot; the refusal log line for driver.hda0 was not observed.
- Not checked: whether the audio server multiplexes its own clients correctly before forwarding.
