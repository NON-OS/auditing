# NKA-CLOSED-2026-075: Camera driver format counter cannot reach 256 because the configuration descriptor is cut at 512 bytes

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_uvc listing and nonos_uvc parser |
| Location | kernel:userland/capsule_driver_uvc/src/listing.rs:30,48; kernel:userland/nonos_uvc/src/walk.rs:33-63; kernel:userland/nonos_uvc/src/vs.rs:30-41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the camera driver increments a one-byte format counter without a cap, so a hostile camera with 256 or more format descriptors could abort the capsule when overflow checks are on.

## Why it is not a finding

Every configuration descriptor the driver parses is cut at 512 bytes (kernel:userland/nonos_usbnet/src/xhci/wire.rs:28, kernel:userland/nonos_usbnet/src/found.rs:47-49, kernel:userland/nonos_usbnet/src/xhci/read_shared.rs:39-46). The parser pushes a format only for a descriptor of at least 11 bytes (MJPEG) or 27 bytes (uncompressed) after a video streaming interface (kernel:userland/nonos_uvc/src/vs.rs:30-41, kernel:userland/nonos_uvc/src/walk.rs:50), so at most (512-27)/11 = 44 formats exist and the counter at kernel:userland/capsule_driver_uvc/src/listing.rs:48 reaches at most 44. Separately, the capsule has its own release profile without overflow checks (kernel:userland/capsule_driver_uvc/Cargo.toml:29-34), so a wrap and not an abort would result if the bound were ever raised. A saturating add would keep the listing hardened.

## Routes tried

1. Many small format descriptors: the smallest accepted is 11 bytes, so 44 fit in 512 bytes.
2. Several configurations: only one configuration supplies the formats (kernel:userland/capsule_driver_uvc/src/bind.rs:32).
3. Overflow behaviour: the capsule's own profile sets no overflow checks, and the build notes say capsules ship without them (kernel:userland/capsule_driver_uvc/Cargo.toml:29-34, kernel:tools/nix/checks.nix:95-97).
4. The 4000 byte listing chunk bound: it does not by itself stop 256 formats at 7 bytes each, but the 512 byte descriptor bound does (kernel:userland/capsule_driver_uvc/src/wire.rs:36).

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
