# NKA-CLOSED-2026-051: HDA stream interrupt shift cannot exceed bit 15 because only the first output or bidirectional descriptor reaches it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | HDA audio driver capsule, stream start |
| Location | kernel:userland/capsule_driver_hda/src/controller/stream_run/start.rs:70; kernel:userland/capsule_driver_hda/src/setup/place.rs:56-71; kernel:userland/capsule_driver_hda/src/controller/stream_layout.rs:32-52 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The HDA driver enables a stream interrupt with 1u32 shifted by global_index, which layout() can set up to 63, so a shift of 32 or more could wrap in a release build and enable the wrong interrupt bit.

## Why it is not a finding

The only descriptor that ever reaches the shift is the one chosen by output_descriptor, which returns the first output descriptor or, failing that, the first bidirectional one (kernel:userland/capsule_driver_hda/src/setup/place.rs:56-71). layout() places input streams first, so that descriptor's global_index equals the input stream count, and the input count is a 4-bit field of GCAP, at most 15 (kernel:userland/capsule_driver_hda/src/controller/streams.rs:17-19). The shift at kernel:userland/capsule_driver_hda/src/controller/stream_run/start.rs:70 is therefore always in range.

## Routes tried

1. Every StreamRun constructor: the only one takes the index stored once from the chosen output descriptor, and no IPC input sets it.
2. The layout report operation prints indexes up to 63 but does not shift. Not the path.
3. A hostile GCAP with all bits set: input 15, so the first output index is 15 and the shift is 1 << 15, in range.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Residual: layout() can produce indexes up to 63 while the stream count caps at 30, so a future caller choosing a later descriptor would hit the shift. A checked shift would remove the latent case.
