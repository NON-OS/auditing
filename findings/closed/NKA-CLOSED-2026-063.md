# NKA-CLOSED-2026-063: Ethernet driver netvsc: raw transmit and receive without an in-driver sender check are reachable only by net.core and net.l2

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | netvsc driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_netvsc/src/serve.rs:51-68, kernel:userland/nonos_wifi_core/src/netif/gate.rs:17-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the netvsc driver serves raw Ethernet transmit and receive to any sender that can message it, while the Wi-Fi drivers restrict the same link to net.core, so another capsule could send frames around the route net.core chose.

## Why it is not a finding

The kernel holds driver.netvsc0 so that only the owners of net.core and net.l2 can send to its inbox, and a send from any other capsule is refused before it is queued. The card is listed in kernel:src/services/registry/nics.rs:54, callers_of returns the card stack list (kernel:src/services/registry/held.rs:53-59, kernel:src/services/registry/held_cards.rs:23-39), and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/services/registry/held_gate.rs:31-40). The Wi-Fi drivers add an in-driver check because their held list also admits the settings panels, which must not send frames (kernel:userland/nonos_wifi_core/src/netif/gate.rs:17-24). The wired list does not admit them. What remains is a defence-in-depth gap, not a route for an outside capsule: the netvsc loop tests only from != 0 and from != its own pid (kernel:userland/capsule_driver_netvsc/src/serve.rs:55) and then answers.

## Routes tried

1. Looked up whether driver.netvsc0 is held at the kernel: it is a card in the table at kernel:src/services/registry/nics.rs:54, so callers_of returns the card stack (kernel:src/services/registry/held.rs:53-59) and the list is net.core and net.l2 (kernel:src/services/registry/held_cards.rs:23-39). This stops any other capsule.
2. Tried to send by name: the send path calls caller_may_reach, and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/peers_check.rs:54-63, kernel:src/services/registry/held_gate.rs:31-40). Refused.
3. Tried to send by process id or by the driver's reply endpoint: both pass through the inbox-wide gate, which applies the list of every endpoint the driver serves (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-50, kernel:src/services/registry/peers_inbox.rs:29-34, kernel:src/services/registry/held_gate.rs:51-58, kernel:src/services/registry/addressed.rs:33-39). Refused.
4. Tried to claim a listed name at run time: only five net.* names can be claimed, and only by a capsule spawned from the system namespace (kernel:src/syscall/microkernel/ipc/register_allowed.rs:25-44). No route.
5. Tried injecting a reply into the driver: a reply needs a pending call that the driver made, and the driver does not call arbitrary capsules. No route.
6. Noticed that the settings capsule names driver.netvsc0 (kernel:userland/capsule_settings/src/wifi/station_ask.rs:24) but is not on the wired list, so its send is refused. That is a function question and has no security effect.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
