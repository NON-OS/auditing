# NKA-CLOSED-2026-053: The I2C controller driver serves any sender but the kernel admits only the I2C HID driver to its inbox

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | I2C PCI controller driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_i2c_pci/src/server/runner.rs:19-29; kernel:src/services/registry/held_table.rs:48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The I2C controller driver acts on any request whose sender pid is not zero, so a less-trusted capsule could write bytes to the touchpad over I2C, read replies, drain doorbell events and learn the claim epoch and MMIO grant id.

## Why it is not a finding

The driver checks only sender_pid != 0 (kernel:userland/capsule_driver_i2c_pci/src/server/runner.rs:19-29), but the kernel holds driver.i2c_pci0 to the owner of driver.i2c_hid0 (kernel:src/services/registry/held_table.rs:48), and driver.i2c_hid0 is itself kernel-only (kernel:src/services/registry/held_table.rs:34), so no capsule can pose as its caller. Other senders are refused on the name and pid routes (kernel:src/services/registry/peers_check.rs:54-61; kernel:src/services/registry/peers_inbox.rs:29-34). The side claim of a read length up to 65535 is stopped by the length check before the bus is touched (kernel:userland/capsule_driver_i2c_pci/src/transaction/engine/transfer.rs:35).

## Routes tried

1. Driver side: runner dispatches any sender pid other than zero. True, the gate is earlier.
2. Kernel held list: driver.i2c_pci0 is held to driver.i2c_hid0. Stopped for every other capsule.
3. Reply-endpoint and by-pid bypass: closed by the check over every endpoint the process serves.
4. Read length up to 65535: refused by valid_lengths, which caps reads at 1024 (kernel:userland/capsule_driver_i2c_pci/src/transaction/types/valid_lengths.rs:18-19).
5. Doorbell drain and epoch and grant id reply: reach only the admitted caller; the epoch use was not pursued further.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- No boot. Not checked: whether driver.i2c_hid0 forwards caller-chosen bytes, though it has no capsule clients by the held list.
