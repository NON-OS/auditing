# NKA-CLOSED-2026-025: PCI probe stores BARs without the address validator, but the broker MMIO map refuses RAM and kernel image ranges

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | PCI driver BAR probe and hardware broker MMIO map |
| Location | kernel:src/drivers/pci/manager/probe.rs:34; kernel:src/drivers/pci/bar/validation.rs:53-77; kernel:src/hardware/broker/mmio/map.rs:55; kernel:src/hardware/broker/mmio/forbidden_ranges.rs:40-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The PCI probe decodes BARs without the address validator, and the validator never rejects RAM, so a hostile function might make the broker map a BAR that aliases kernel memory or RAM for a capsule.

## Why it is not a finding

The probe does use the unchecked decoder (kernel:src/drivers/pci/manager/probe.rs:34), but the grant path checks again. MkMmioMap calls forbidden_ranges::admit on the mapped pages (kernel:src/hardware/broker/mmio/map.rs:55), which refuses any page touching an EFI memory map entry that is not reserved or device memory, the kernel image frames and the IOMMU register windows, and refuses everything if the memory map is missing (kernel:src/hardware/broker/mmio/forbidden_ranges.rs:40-47). A capsule cannot set a BAR, because config writes to BARs are refused (kernel:src/hardware/broker/pci/allowlist.rs:17-27).

## Routes tried

1. Followed the probe result to the broker table and the MMIO map call: the forbidden range check applies at map time.
2. Looked for kernel drivers that map a probed BAR directly: none.
3. Checked whether a capsule can write BAR registers: refused by the config write allowlist.
4. Residual, not a finding here: the forbidden set does not list the LAPIC, IOAPIC or HPET pages on the PCI map path. It needs a hostile device and was not shown on any machine or run.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
