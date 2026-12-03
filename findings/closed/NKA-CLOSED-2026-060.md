# NKA-CLOSED-2026-060: Intel display driver: monitor mode sizes are bounded before the unchecked u32 multiplications that size the GGTT windows

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel display driver capsule, display takeover setup |
| Location | kernel:userland/capsule_driver_intel_display/src/setup/take_plan.rs:56-68, kernel:userland/capsule_driver_intel_display/src/setup/take_head.rs:69-74 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that unchecked u32 multiplications in the takeover window sizing could wrap for a large monitor mode from a hostile display (A3), making the GGTT windows smaller than the surfaces mapped into them and so letting windows overlap.

## Why it is not a finding

Every mode reaches the multiplication already limited to at most 8192 by 4096. Panel::read admits a mode only if fits(w, h) holds (kernel:userland/nonos_gfx_serve/src/panel.rs:42-47), and fits is (640..=8192) by (480..=4096) (kernel:userland/capsule_driver_intel_display/src/display/panel_fits.rs:20-23). The firmware pipe size is read from 13 and 12 bit fields plus one (kernel:userland/capsule_driver_intel_display/src/engine/takeover.rs:66). So run() computes at most (8192*4)*4096 = 2^27 before the division by 4096, and need is 4 * 32768 + 320 (take_plan.rs:66), far below u32::MAX.

## Routes tried

1. Looked at DisplayID type I and type VII sizes of up to 65536: they are dropped by fits() in Panel::read and never reach run().
2. Looked at the preferred mode: it is filtered by the same fits() (panel.rs:42).
3. Looked at the firmware pipe size: bounded by the 13 and 12 bit fields.
4. Looked at a later mode set choosing a bigger mode than the window holds: the change goes through the same fits() filter and the timing must come from the monitor list (kernel:userland/capsule_driver_intel_display/src/display/mode_set.rs:56), and GGTT runs are bounded by kernel:userland/capsule_driver_intel_display/src/engine/ggtt_range.rs:39-47 and kernel:userland/capsule_driver_intel_display/src/engine/ggtt.rs:40-42.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
- Traced the size from the EDID parser entry to the multiplication at the audited commit.
