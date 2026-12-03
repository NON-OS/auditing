# NKA-CLOSED-2026-056: Scanout rebase arithmetic runs only on sizes already bounded by the mode validation

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel display driver capsule, scanout |
| Location | kernel:userland/capsule_driver_intel_display/src/engine/scanout_mode.rs:43-61; kernel:userland/capsule_driver_intel_display/src/display/panel_fits.rs:21-23 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Scanout::rebase computes stride and page count from a caller-supplied size in unchecked u32 arithmetic and mutates its surface state before the plane code validates the size, so an oversized size could wrap the page count and leave the scanout inconsistent.

## Why it is not a finding

The arithmetic is unchecked (kernel:userland/capsule_driver_intel_display/src/engine/scanout_mode.rs:43-44) but every caller passes a bounded size. MODE_SET filters the size through fits(), which allows only 640..=8192 by 480..=4096 (kernel:userland/capsule_driver_intel_display/src/display/panel_fits.rs:21-23, used at kernel:userland/capsule_driver_intel_display/src/display/mode_set.rs:56) before any arithmetic, and the other two callers replay a size the scanout already holds. The scanout's width and height are written only after plane programming accepted them or from those callers, so by induction they stay within 8192 by 4096 and the largest product is 2^27, with no u32 wrap.

## Routes tried

1. MODE_SET with huge width and height: stopped by fits() before the arithmetic.
2. Firmware-set PIPESRC at takeover: the fields are 13 and 12 bits and Scanout::start refuses sizes outside the plane limits before the scanout exists.
3. Link maintenance and undo replaying a stored size: stored sizes are only validated ones.
4. State mutated before program() can fail: true, but with a bounded size the remaining failure is a stride or alignment refusal, which runs undo and relights the old size or marks the output Back (kernel:userland/capsule_driver_intel_display/src/display/mode_undo.rs:38-46). Designed recovery.
5. Release profile without overflow checks: true, irrelevant because no wrap is reachable.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- No boot.
