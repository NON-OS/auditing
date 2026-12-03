# NKA-CLOSED-2026-028: The loader disk mirror extent end is added without a check, but the shipped loader bounds every extent by disk capacity

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | block device mirror of the loader copy |
| Location | kernel:src/hardware/block_device/mirror/serve.rs:32; kernel:src/hardware/block_device/mirror/find.rs:47-55; kernel:nonos-bootloader/src/loader/file/disk_mirror/copy.rs:36-50 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The block read from the loader copy adds the extent start and sector count, both from the loader record, without a checked add, so a large start value could overflow and panic the kernel on a block read.

## Why it is not a finding

The unchecked add is real (kernel:src/hardware/block_device/mirror/serve.rs:32), but the record is written only by the boot loader, which is in the trust base, and the shipped loader bounds every extent end by the disk capacity. Capacity is computed with a checked multiply and divided by 512 (kernel:nonos-bootloader/src/loader/file/disk_mirror/copy.rs:36-40), and each import is refused when its end exceeds it, so start plus sectors stays below 2^55. A forged record needs control of the loader itself.

## Routes tried

1. Checked who writes the extent start: the loader, from the kept list, with the end bounded by capacity.
2. Checked the record source: no capsule or syscall writes that module.
3. Checked the short circuit: the add runs only when the requested block is at or above the extent start.
4. Not checked: a boot with a hand built record, and the secondary note that the mapped test checks only the two ends of a range. Nothing was built or run.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
