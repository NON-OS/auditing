# NKA-CLOSED-2026-036: PCI address packing in the ACPI capsule does not mask device and function fields

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ACPI capsule PCI configuration access |
| Location | kernel:userland/capsule_acpi/src/sys/acpi_pci.rs:24-27 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

pci_address shifts the device and function numbers without masking them to 5 and 3 bits, so a device number of 32 or more would set the low bit of the bus field and address a different bus.

## Why it is not a finding

The packing has no mask, but every producer of a device tuple in the capsule yields a device below 32 and a function below 8. Firmware _ADR values outside that range are dropped (kernel:userland/nonos_aml/src/platform/pci_path.rs:35-44), kernel-derived ids split the devfn byte (kernel:userland/capsule_acpi/src/sys/function_of.rs:40-41), bridge expansion iterates 0..32 and 0..8 (kernel:userland/capsule_acpi/src/hotplug/state.rs:60-61), and native hot plug decodes through unpack, which masks with 0x1F and 7 (kernel:src/hardware/broker/acpi/slot_wire.rs:57-63).

## Routes tried

1. Enumerated every call to pci_read, pci_write, probe_function, depart, usb_ports and external_port in the capsule outside sys/ and traced each tuple to one of the four producers.
2. Checked the other shift sites (kernel:userland/capsule_acpi/src/sys/ports.rs:28-30, pci_depart.rs:41, pci_probe.rs:27): with the bounded inputs there is no carry. The kernel re-checks devfn as a byte (kernel:src/syscall/microkernel/acpi/depart.rs:46-47).
3. Checked the kernel side: the MkAcpiPci handler rejects high bits (kernel:src/syscall/microkernel/acpi/pci.rs:31-43) but cannot detect a carried device bit by design, so the capsule-side bound is what holds.
4. Checked that IPC callers do not supply raw bus, device, function values.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: latent hardening only. Mask in pci_address as slot_wire::pack does.
