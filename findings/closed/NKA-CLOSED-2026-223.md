# NKA-CLOSED-2026-223: The UHCI host driver gives out slots with no per client cap; this duplicates an earlier candidate on the same code and is already low

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | driver.uhci0 slot handling (capsule_driver_uhci) |
| Location | kernel:userland/capsule_driver_uhci/src/server/many/serve.rs:47; kernel:userland/capsule_driver_uhci/src/server/many/slots.rs:27-35 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

One client of driver.uhci0 can take every free host slot with repeated OP_ENABLE_SLOT, so other clients get E_BUSY.

## Why it is not a finding

Duplicate of candidate u040-c2 on the same code, whose checking already recorded OP_ENABLE_SLOT in slots.rs with no per client cap, and the same class as the residual noted for the xhci host driver. The facts hold: enable takes the first free slot for the pid with no count per pid and answers E_BUSY when none is left (kernel:userland/capsule_driver_uhci/src/server/many/slots.rs:27-34). The effect is limited. The kernel's send gate lets only the platform USB class and hub drivers reach driver.uhci0 (kernel:src/services/registry/usb_hosts.rs:29-30; kernel:src/services/registry/held_table.rs:56), and a slot whose holder has died is taken back by the sweep (kernel:userland/capsule_driver_uhci/src/server/many/owners.rs:48-57). So the denial needs a compromised platform driver, lasts only while it is alive, and has no memory, privilege or data effect.

## Routes tried

1. Read the enable handler and confirmed there is no per pid count.
2. Checked the owner death cleanup: the periodic sweep disables every held slot whose holder is dead, and a live pid may take over such a slot, which bounds the duration but not a live hoarder.
3. Checked which processes can send to the driver: the kernel held table lists the platform USB drivers only. This was read from the table entries and not traced again line by line.
4. Searched the earlier checks for the same code: the uhci candidate u040-c2 and the xhci residual cover it.
5. Duplicate check against the published list: no entry found.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
