# NKA-CLOSED-2026-219: igb register accessors are not checked against the BAR0 window size

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | igb network driver capsule (userland/capsule_driver_igb) |
| Location | kernel:userland/capsule_driver_igb/src/regs.rs:34-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The driver maps the size the device reports for BAR0 and then touches register offsets up to 0x5B5C with unchecked volatile accesses, so a device reporting a small BAR0 could make the capsule access beyond its mapping.

## Why it is not a finding

The observation is true at the commit: the accessors leave the bound to the caller (regs.rs:34-47) and discovery requires only a non-zero BAR0 size (kernel:userland/capsule_driver_igb/src/discover/scan.rs:47-50). It has no security effect found because only a PCI function carrying an igb identity and a short BAR0 can reach it, and the result is a page fault that ends the igb capsule. The kernel bounds the map to the real BAR (kernel:src/hardware/broker/mmio/map.rs:53), and the driver makes one MMIO map in a window with nothing mapped after it (kernel:src/hardware/broker/windows.rs:31-32), so an overrun faults and does not touch another mapping. A hostile device without an IOMMU already reaches all memory (NKA-2026-030). Refusing a BAR0 smaller than the register file in discovery would be a worthwhile robustness fix.

## Routes tried

1. Checked the kernel map length against the BAR: it is clamped to the BAR window.
2. Checked what lies after the mapping in the capsule's MMIO window: nothing, as there is only one map and no neighbour.
3. Checked who sets the BAR size: device or firmware only, no capsule or syscall party.
4. Did not boot with a short BAR device.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
