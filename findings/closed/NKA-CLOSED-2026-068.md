# NKA-CLOSED-2026-068: Wi-Fi driver rtl8821ce: connect, disconnect, scan and status requests are reachable only by the network stack and the settings panels

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | rtl8821ce driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_rtl8821ce/src/serve/answer.rs:44-61 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the rtl8821ce driver gates only the net.core link family by sender and serves connect, disconnect, scan, link and status requests to any sender, so a capsule other than the settings panel or net.core could join a network or read scan data.

## Why it is not a finding

The kernel holds driver.rtl8821ce0 so that only the owners of net.core, app.settings, app.settings.1, app.settings.2 and app.setup_wizard can send to its inbox, and a send from any other capsule is refused before it is queued. The card is listed in kernel:src/services/registry/nics.rs:61, callers_of returns the card stack list (kernel:src/services/registry/held.rs:53-59, kernel:src/services/registry/held_cards.rs:23-39), and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/services/registry/held_gate.rs:31-40). The panels are the intended users of the control family (kernel:userland/nonos_wifi_core/src/netif/gate.rs:17-24). What remains is a defence-in-depth gap, not a route for an outside capsule: answer() checks the sender only for the link family (kernel:userland/capsule_driver_rtl8821ce/src/serve/answer.rs:46-48) and hands the rest to control() without it (answer.rs:61), so net.core could issue panel operations it has no use for.

## Routes tried

1. Looked up whether driver.rtl8821ce0 is held at the kernel: it is a card in the table at kernel:src/services/registry/nics.rs:61, so callers_of returns the card stack (kernel:src/services/registry/held.rs:53-59) and the list is net.core, app.settings, app.settings.1, app.settings.2 and app.setup_wizard (kernel:src/services/registry/held_cards.rs:23-39). This stops any other capsule.
2. Tried to send by name: the send path calls caller_may_reach, and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/peers_check.rs:54-63, kernel:src/services/registry/held_gate.rs:31-40). Refused.
3. Tried to send by process id or by the driver's reply endpoint: both pass through the inbox-wide gate, which applies the list of every endpoint the driver serves (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-50, kernel:src/services/registry/peers_inbox.rs:29-34, kernel:src/services/registry/held_gate.rs:51-58, kernel:src/services/registry/addressed.rs:33-39). Refused.
4. Tried to claim a listed name at run time: only five net.* names can be claimed, and only by a capsule spawned from the system namespace (kernel:src/syscall/microkernel/ipc/register_allowed.rs:25-44). No route.
5. Tried injecting a reply into the driver: a reply needs a pending call that the driver made, and the driver does not call arbitrary capsules. No route.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
