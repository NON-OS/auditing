# NKA-CLOSED-2026-261: Unchecked rect arithmetic and the software cursor write in the compositor are fed only canvas clipped values

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | compositor (frame_pacer, display) rect arithmetic and cursor blit |
| Location | kernel:userland/compositor/src/display/mirror_rule.rs:40,54-55; kernel:userland/compositor/src/frame_pacer/band_meet.rs:21-24; kernel:userland/compositor/src/frame_pacer/extend.rs:77-78; kernel:userland/compositor/src/frame_pacer/lens.rs:62; kernel:userland/compositor/src/frame_pacer/cursor.rs:38-55 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Several compositor helpers add u32 rect and layer fields without checked arithmetic, and the software cursor blit does a raw volatile write whose bounds depend on its caller, so a client could wrap a rect or write outside the backing buffer.

## Why it is not a finding

Every client supplied coordinate reaches these sums only after it is clipped to the canvas. Layer geometry from both submit paths is built with Placed::layer, which refuses x or y at or past the canvas and cuts width and height to what is left (kernel:userland/compositor/src/requests/place.rs:46-50; kernel:userland/compositor/src/server/handlers/scene_submit.rs:41), so the sums on layer rects cannot wrap. Damage rects are clipped before they are accumulated. A cursor position is dropped unless it is on the canvas (kernel:userland/compositor/src/server/handlers/cursor_update.rs:31-33; kernel:userland/compositor/src/requests/pointer.rs:62-64). The cursor write is bounded: it is called only with the backing's own width and height (kernel:userland/compositor/src/frame_pacer/compose.rs:60), the backing stride is a checked width times 4 and its byte length is stride times height (kernel:userland/compositor/src/setup/canvas_floor.rs:47-50), and the blit tests px < sw and py < sh before writing (kernel:userland/compositor/src/frame_pacer/cursor.rs:40), so the offset stays under the byte length. Overflow checks are off in the release profile (kernel:userland/compositor/Cargo.toml:25-31), so this clipping is the only guard. It is defence in depth, not a flaw reachable by a client.

## Routes tried

1. Layer submit and keyed submit: clipped to the canvas by Placed::layer.
2. Damage commit: clipped to the canvas before accumulation, so union and intersect work on canvas bounded rects.
3. Cursor update: a position off the canvas is dropped, so cx + col stays far below u32 max.
4. Cursor write target: the only caller passes the backing, whose size is consistent with the offset arithmetic. The screenshot path passes no cursor.
5. Other cited sums take the compositor's own indicator band and canvas bounded rects. Not checked: display driver supplied mode sizes near u32 limits, because that driver is trusted and the width times 4 is a checked multiply.
6. Duplicate check: none found.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
