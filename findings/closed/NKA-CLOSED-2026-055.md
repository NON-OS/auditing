# NKA-CLOSED-2026-055: Intel display cursor coordinate subtraction cannot overflow because the only admitted sender clamps to zero or more

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel display driver capsule, cursor |
| Location | kernel:userland/capsule_driver_intel_display/src/display/cursor.rs:58; kernel:userland/nonos_gfx_wire/src/body/cursor.rs:50-66 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The display driver subtracts the hot spot from cursor x and y values taken straight from the wire with no range check, so a CURSOR request with x below i32::MIN plus 64 would overflow, wrapping in release and aborting a debug build.

## Why it is not a finding

The subtraction is unchecked and the wire decoder range-checks only size and hot spot, not x or y (kernel:userland/nonos_gfx_wire/src/body/cursor.rs:56-66). But the only admitted sender is the compositor (driver.intel_display0 is a display endpoint, kernel:src/services/registry/displays.rs:35, held to the compositor, kernel:src/services/registry/held_table.rs:70), and the compositor builds each coordinate from a u32 clamped to the range 0 to i32::MAX (kernel:userland/compositor/src/display/cursor_rule.rs:29-37). So x minus hot_x is at least -63, with no overflow. In a release build a wrapped value would still be clamped by unsigned_abs().min(0xFFF) (kernel:userland/capsule_driver_intel_display/src/engine/cursor.rs:35).

## Routes tried

1. Sender gate: only the compositor may send CURSOR, enforced on the name, reply-name and pid routes (kernel:src/services/registry/peers_check.rs:54-61; kernel:src/services/registry/peers_inbox.rs:29-34).
2. What the compositor sends: clamped to 0 or more (cursor_rule.rs:29-37); the mirrored-head path takes v.max(0); the hide path sends (0,0).
3. Release wrap consequence: the engine clamps magnitude to 0xFFF, so a wrapped value only moves the cursor.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Hardening note: use saturating_sub in the driver so it does not depend on the compositor's clamp.
- No boot.
