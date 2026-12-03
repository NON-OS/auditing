# NKA-CLOSED-2026-222: SPI HID driver is not on the kernel's caller list for the acpi endpoint

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | SPI HID driver capsule and service registry |
| Location | kernel:src/services/registry/held_table.rs:60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The SPI HID driver needs the acpi service's serial-bus lookup at setup, but the kernel's list of callers admitted to the acpi endpoint does not include it, so the call may be refused.

## Why it is not a finding

The observation is true at the commit: the acpi endpoint is held to power, desktop_shell and three other names, not the SPI HID driver (held_table.rs:60), while the acpi capsule's own policy admits it (kernel:userland/capsule_acpi/src/server/policy.rs:28,45) and the driver calls it in setup (kernel:userland/capsule_driver_spi_hid/src/acpi/call.rs:27-57). It has no security effect because the mismatch makes the kernel stricter than the capsule, so nothing extra is admitted and the request fails closed. The only result is that HID over SPI cannot find its device on such hardware, a functional defect from the project's own allow-list mismatch. Adding the driver to the acpi entry and a test that the two lists agree would be a worthwhile fix.

## Routes tried

1. Checked a send path that skips the list: sends by port and by pid both go through the endpoint gate and are refused.
2. Checked whether any run-time hold adds the driver to the list: the table is constant and no code adds names.
3. Checked the project tests: none assert that this driver reaches acpi.
4. Boot on SPI HID hardware was not done, so the refusal was not seen in a log.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
