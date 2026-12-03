# NKA-CLOSED-2026-061: Wi-Fi driver iwlwifi: join and control requests without an in-driver sender check are reachable only by the network stack and the settings panels

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | iwlwifi driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_iwlwifi/src/server/runner.rs:36-65, kernel:userland/capsule_driver_iwlwifi/src/server/control/route.rs:35-49, kernel:userland/capsule_driver_iwlwifi/src/server/link_serve.rs:25-27 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the iwlwifi driver gates link frames to net.core but serves connect, disconnect, status and scan requests to any sender, so any capsule that can message the driver could disconnect the radio, force a join to a chosen network, or read scan results.

## Why it is not a finding

The kernel holds driver.iwlwifi0 so that only the owners of net.core, app.settings, app.settings.1, app.settings.2 and app.setup_wizard can send to its inbox, and a send from any other capsule is refused before it is queued. The card is listed in kernel:src/services/registry/nics.rs:60, callers_of returns the card stack list (kernel:src/services/registry/held.rs:53-59, kernel:src/services/registry/held_cards.rs:23-39), and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/services/registry/held_gate.rs:31-40). The panels are the components that scan, join and disconnect by design (kernel:userland/nonos_wifi_core/src/netif/gate.rs:17-24). What remains is a defence-in-depth gap, not a route for an outside capsule: the driver relies on the kernel list alone for the join and control family, because route() looks only at the magic and operation (route.rs:35-49) and the loop drops only sender 0 (runner.rs:41-46).

## Routes tried

1. Looked up whether driver.iwlwifi0 is held at the kernel: it is a card in the table at kernel:src/services/registry/nics.rs:60, so callers_of returns the card stack (kernel:src/services/registry/held.rs:53-59) and the list is net.core, app.settings, app.settings.1, app.settings.2 and app.setup_wizard (kernel:src/services/registry/held_cards.rs:23-39). This stops any other capsule.
2. Tried to send by name: the send path calls caller_may_reach, and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/peers_check.rs:54-63, kernel:src/services/registry/held_gate.rs:31-40). Refused.
3. Tried to send by process id or by the driver's reply endpoint: both pass through the inbox-wide gate, which applies the list of every endpoint the driver serves (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-50, kernel:src/services/registry/peers_inbox.rs:29-34, kernel:src/services/registry/held_gate.rs:51-58, kernel:src/services/registry/addressed.rs:33-39). Refused.
4. Tried to claim a listed name at run time: only five net.* names can be claimed, and only by a capsule spawned from the system namespace (kernel:src/syscall/microkernel/ipc/register_allowed.rs:25-44). No route.
5. Tried injecting a reply into the driver: a reply needs a pending call that the driver made, and the driver does not call arbitrary capsules. No route.
6. Did not check whether the settings panel or the setup wizard could themselves be driven by another capsule to issue a join with a chosen network name. That is a question about those panels and is outside this claim.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
