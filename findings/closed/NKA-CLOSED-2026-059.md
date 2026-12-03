# NKA-CLOSED-2026-059: Intel display driver: a cursor image longer than the first and a band row index that wraps do not reach the DMA grant copy

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel display driver capsule, frame grants |
| Location | kernel:userland/capsule_driver_intel_display/src/frames.rs:62-85 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the display driver's cursor image copy uses the length of each new image although the grant was sized by the first image, and that the band row bound check adds to a row offset without an overflow check, so a client could write past the DMA grant.

## Why it is not a finding

The only caller of the cursor copy always passes exactly 16384 bytes, and the only caller of the band row copy bounds the row before the call. show_cursor takes slot.get(..IMAGE) with IMAGE = 64*64*4 and returns EINVAL on a shorter slot (kernel:userland/capsule_driver_intel_display/src/display/cursor.rs:37-48), so the first grant of 16384 bytes (kernel:userland/capsule_driver_intel_display/src/frames.rs:63-66) is the size of every later copy (frames.rs:69). band_image requires (y + 1) * STRIDE <= BYTES before it calls band_row (kernel:userland/capsule_driver_intel_display/src/display/direct.rs:86-89), with STRIDE 512 and BYTES 512*32 (kernel:userland/capsule_driver_intel_display/src/engine/band_plane.rs:38-41), so y is at most 31 and the sum at + STRIDE stays below 16384.

## Routes tried

1. Sent a second cursor shape with a larger slot: the slice is cut to 16384 bytes by get(..IMAGE), so the copy length does not grow.
2. Sent a shorter slot: EINVAL is returned and nothing is copied.
3. Tried a very large band height or row: the caller check returns None at y = 32, and (y + 1) * 512 cannot overflow usize on a 64-bit target for any u32 height.
4. Tried a grant smaller than requested: map_one returns None on refusal before any copy (kernel:userland/capsule_driver_intel_display/src/dma_pair.rs:34-45).

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
