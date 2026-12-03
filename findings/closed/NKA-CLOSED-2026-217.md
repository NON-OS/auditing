# NKA-CLOSED-2026-217: EHCI driver turns bus mastering on before the controller is halted

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | USB EHCI driver capsule (userland/capsule_driver_ehci) |
| Location | kernel:userland/capsule_driver_ehci/src/setup/pci.rs:26-31 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The driver writes the command register with bus master set right after the claim, before the schedule region exists and before the controller is halted and reset, so a controller left running by firmware could access memory in that window.

## Why it is not a finding

The observation is true at the commit: pci::enable sets memory space, bus master and interrupt disable (pci.rs:26-31) straight after the claim (kernel:userland/capsule_driver_ehci/src/setup/sequence.rs:44-45), and the halt and reset happen later in start (kernel:userland/capsule_driver_ehci/src/hc/start.rs:38-48). No adversary chooses the trigger: it needs firmware to leave the controller running with stale schedule pointers, and firmware is trusted in the threat model. With an IOMMU in service the device is confined to its grants, and without one a claimed device can already reach all memory, which is the published informational item NKA-2026-030. The broker also clears bus master at claim and on release (kernel:src/hardware/broker/claim/claim.rs:40-42 and kernel:src/hardware/broker/claim/release.rs:55), though the driver turns it back on. Enabling bus master only after the lists are built, as the e1000e driver does, would be a worthwhile hardening change.

## Routes tried

1. Checked whether the broker leaves bus master off at claim: it does, but the allowed command write lets the driver set it again.
2. Checked whether the claim time reset halts the controller: only a function level reset is offered, which many integrated EHCI functions do not have.
3. Checked release: the broker stops bus master on release, so a failed attempt does not leave mastering on.
4. Looked for an attacker who chooses the stale state: none found. Related to NKA-2026-030 but the ordering is a separate code observation.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
