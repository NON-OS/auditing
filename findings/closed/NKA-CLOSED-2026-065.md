# NKA-CLOSED-2026-065: OHCI driver: the port status request is reachable only by the USB class drivers and the hub walker

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | OHCI driver capsule, port status request |
| Location | kernel:userland/capsule_driver_uhci/src/server/many/serve.rs:44-48, kernel:userland/capsule_driver_ohci/src/server/handlers/ports.rs:36-40 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the OHCI driver answers the port status request without the slot ownership check and clears each port's connect-change bit as it reports it, so a less trusted capsule could poll it and consume the one-shot flag, causing a lost hotplug notification.

## Why it is not a finding

The code fact holds: OP_PORT_STATUS is matched before the slot guard (kernel:userland/capsule_driver_uhci/src/server/many/serve.rs:44-48) and the handler writes PORT_CSC back to clear it (kernel:userland/capsule_driver_ohci/src/server/handlers/ports.rs:36-40). But the kernel holds driver.ohci0 (kernel:src/services/registry/usb_hosts.rs:29-30) to USB_CLIENTS (kernel:src/services/registry/held_table.rs:54-56), so only the USB class drivers and the hub walker, which are platform driver capsules, can send to it (kernel:src/services/registry/held.rs:53-59, kernel:src/services/registry/held_gate.rs:31-40). The residual is that one holder can consume a change bit another holder would have seen.

## Routes tried

1. Looked up the held list for driver.ohci0: USB_CLIENTS. This stops an application capsule.
2. Tried to send by name: refused at caller_may_reach (kernel:src/services/registry/peers_check.rs:54-63).
3. Tried to send by process id or by the reply endpoint: refused by the inbox-wide gate (kernel:src/services/registry/peers_inbox.rs:29-34, kernel:src/services/registry/held_gate.rs:51-58, kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-49).
4. Looked at squatting on the name: driver.* names are reserved system names (kernel:src/services/registry/system_names.txt). Not traced further.
5. Not checked: the xHCI and EHCI port status handlers, and whether a USB class driver that parses device data could be taken over, which would make the residual a lateral step.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
