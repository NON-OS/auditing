# NKA-CLOSED-2026-076: Virtio GPU transfer offset cannot overflow because every rectangle is clipped inside a surface of at most 4096 by 4096

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_virtio_gpu transfer commands |
| Location | kernel:userland/capsule_driver_virtio_gpu/src/device/cmd/batch_2d.rs:47-49; kernel:userland/capsule_driver_virtio_gpu/src/device/cmd/transfer_to_host_2d.rs:35-44 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the transfer offset y*(width*4)+x*4 is computed in unchecked 64-bit arithmetic from 32-bit rectangle fields, so a caller that sends an unclipped rectangle could overflow it.

## Why it is not a finding

The rectangle is checked inside the current primary surface before the driver sees it (kernel:userland/nonos_gfx_serve/src/flush.rs:33-36, using 64-bit sums in kernel:userland/nonos_gfx_wire/src/body/rect.rs:29-33), and the surface size passed the mode check with a width up to the driver's advertised maximum of 4096 (kernel:userland/nonos_gfx_serve/src/mode_check.rs:35-42, kernel:userland/capsule_driver_virtio_gpu/src/display/describe.rs:37-38). So width, x and y are below 4096 and the offset is below 2^27 at kernel:userland/capsule_driver_virtio_gpu/src/device/cmd/batch_2d.rs:47-49. Only the compositor can send to the driver (kernel:src/services/registry/displays.rs:28-29, kernel:src/services/registry/held_table.rs:70). Using checked_mul in the encoder would be hardening only.

## Routes tried

1. Oversized flush rectangle from the compositor: refused with EINVAL (kernel:userland/nonos_gfx_serve/src/flush.rs:34).
2. A huge mode to inflate the width: refused by the mode check above 4096 (kernel:userland/nonos_gfx_serve/src/mode_check.rs:35-42).
3. A non-compositor sender: refused by the display hold (kernel:src/services/registry/displays.rs:28-29).
4. Overflow-check build question: moot, since no overflow occurs, and the capsule has its own profile without overflow checks (kernel:userland/capsule_driver_virtio_gpu/Cargo.toml:30-35).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
