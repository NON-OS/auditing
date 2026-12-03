# NKA-CLOSED-2026-145: PCI BAR assignment truncates a 32-bit base and can pair slot 5 with config offset 0x28, with no party gaining anything

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | PCI BAR assignment |
| Location | kernel:src/bus/pci/assign/device.rs:38-62; kernel:src/bus/pci/assign/size.rs:49-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said assign_device writes a base into a 32-bit memory BAR cast to u32 without checking it is below 4 GiB, and for a 64-bit BAR in slot 5 writes the high dword to config offset 0x28.

## Why it is not a finding

Both code facts are true at the commit: the base is written as u32 with no range check and the high dword goes to offset + 4 for a 64-bit BAR, so slot 5 reaches 0x28 (kernel:src/bus/pci/assign/device.rs:38-39,52-62; kernel:src/bus/pci/assign/size.rs:49-60). Neither gives a party anything new. On x86_64 the window stays zero, so the allocator returns nothing and no BAR is placed (kernel:src/bus/pci/assign/window.rs:28-40; kernel:src/bus/pci/assign/carve.rs:27-37). The window is set only on aarch64 (kernel:src/arch/aarch64/boot/platform_windows.rs:34-39) from the first 32-bit memory range of the device tree (kernel:src/arch/fdt/find/pci/find.rs:53-69), and the default is below 4 GiB (kernel:src/arch/aarch64/boot/info/defaults.rs:64-65), so truncation needs a non-conforming device tree from boot media, which is trusted for boot. The slot 5 case is chosen by the device through its own BAR readback, and a device can already lie in its BAR registers. The assignment runs once at boot (kernel:src/kernel_core/init/platform/baseline.rs:46), not from a capsule or syscall. It is a robustness note worth fixing: refuse a 32-bit BAR above 4 GiB and treat a 64-bit BAR at slot 5 as invalid.

## Routes tried

1. Read the write path and confirmed no range check and the slot 5 pairing.
2. Traced the window source: set only on aarch64, zero on x86_64 so no BAR is written.
3. Traced the device tree values that could exceed 4 GiB: only a non-conforming range from boot media.
4. Considered a hostile device for slot 5: it gains nothing beyond what a lying BAR already gives it.
5. Checked for a duplicate: it is related to a published finding on the same assign code but covers different defects.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
