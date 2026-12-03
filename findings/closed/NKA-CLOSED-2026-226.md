# NKA-CLOSED-2026-226: virtio-net register BAR length is computed with an unchecked add

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | virtio-net driver capsule (userland/capsule_driver_virtio_net) |
| Location | kernel:userland/capsule_driver_virtio_net/src/setup/registers/grant_mmio.rs:25 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The register grant length is computed with a plain add, while the rng driver uses a checked add, so a BAR size near 2^64 could overflow.

## Why it is not a finding

The observation is true at the commit: the length uses a plain add (grant_mmio.rs:25) and the rng twin uses checked_add. The precondition can hold, because the kernel's unchecked BAR decoder accepts a huge size from the device (kernel:src/drivers/pci/bar/decode.rs:186-195). It has no security effect because every size that wraps gives a length of 0, which the kernel refuses (kernel:src/hardware/broker/mmio/map.rs:48-50), or the build's overflow checks abort the capsule. The only outcome is that the driver for that one device does not start, which a device could cause by not responding. Using the checked add, and rejecting non power of two or overflowing sizes on the kernel's probe path, would be a worthwhile hardening change.

## Routes tried

1. Checked whether the size can be near 2^64: yes, the unchecked decoder does not validate it.
2. Checked the wrapped value: all sizes that wrap give a length of 0, which the map refuses.
3. Checked the overflow checks setting: the capsule would abort if the add is checked, and which profile governs was not settled.
4. Checked the map bound: the kernel clamps the mapping to the BAR window.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
