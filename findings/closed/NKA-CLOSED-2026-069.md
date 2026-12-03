# NKA-CLOSED-2026-069: Wi-Fi driver rtl8852be: Wi-Fi control requests passed to the station without a caller check are reachable only by the network stack and the settings panels

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | rtl8852be driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_rtl8852be/src/serve.rs:49-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the rtl8852be driver gates only link requests to net.core and passes every other request, including connect with credentials, scan, power and status, to the shared station without any caller check.

## Why it is not a finding

The kernel holds driver.rtl8852be0 so that only the owners of net.core, app.settings, app.settings.1, app.settings.2 and app.setup_wizard can send to its inbox, and a send from any other capsule is refused before it is queued. The card is listed in kernel:src/services/registry/nics.rs:64, callers_of returns the card stack list (kernel:src/services/registry/held.rs:53-59, kernel:src/services/registry/held_cards.rs:23-39), and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/services/registry/held_gate.rs:31-40). The driver does what the stated design says: link operations only to net.core, and the settings panel and the setup wizard for the control family alone (kernel:userland/nonos_wifi_core/src/netif/gate.rs:17-24, kernel:userland/capsule_driver_rtl8852be/src/serve.rs:49-56). What remains is a defence-in-depth gap, not a route for an outside capsule: the driver passes the sender to link_admits only for link requests (serve.rs:51) and calls sta.handle without it (serve.rs:54).

## Routes tried

1. Looked up whether driver.rtl8852be0 is held at the kernel: it is a card in the table at kernel:src/services/registry/nics.rs:64, so callers_of returns the card stack (kernel:src/services/registry/held.rs:53-59) and the list is net.core, app.settings, app.settings.1, app.settings.2 and app.setup_wizard (kernel:src/services/registry/held_cards.rs:23-39). This stops any other capsule.
2. Tried to send by name: the send path calls caller_may_reach, and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/peers_check.rs:54-63, kernel:src/services/registry/held_gate.rs:31-40). Refused.
3. Tried to send by process id or by the driver's reply endpoint: both pass through the inbox-wide gate, which applies the list of every endpoint the driver serves (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-50, kernel:src/services/registry/peers_inbox.rs:29-34, kernel:src/services/registry/held_gate.rs:51-58, kernel:src/services/registry/addressed.rs:33-39). Refused.
4. Tried to claim a listed name at run time: only five net.* names can be claimed, and only by a capsule spawned from the system namespace (kernel:src/syscall/microkernel/ipc/register_allowed.rs:25-44). No route.
5. Tried injecting a reply into the driver: a reply needs a pending call that the driver made, and the driver does not call arbitrary capsules. No route.
6. Checked threads of a listed process: caller_group maps a thread to its process (kernel:src/services/registry/peers_check.rs:31-36), so only listed processes' threads pass.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
