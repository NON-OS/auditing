# NKA-CLOSED-2026-067: Ethernet driver rtl8169: receive, transmit and statistics requests are reachable only by net.core and net.l2

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | rtl8169 driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_rtl8169/src/server/runner.rs:42-68, kernel:userland/capsule_driver_rtl8169/src/server/handlers/rx_batch.rs:36-74 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the rtl8169 driver serves requests to any sender and that its single kept batch slot lets a second sender discard frames kept for the first, so a second capsule could take or lose frames meant for net.core.

## Why it is not a finding

The kernel holds driver.rtl8169_0 so that only the owners of net.core and net.l2 can send to its inbox, and a send from any other capsule is refused before it is queued. The card is listed in kernel:src/services/registry/nics.rs:46, callers_of returns the card stack list (kernel:src/services/registry/held.rs:53-59, kernel:src/services/registry/held_cards.rs:23-39), and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/services/registry/held_gate.rs:31-40). A send error in the reply path loses a frame only when the requester's own inbox is full, which is the requester's own doing. What remains is a defence-in-depth gap, not a route for an outside capsule: the loop tests only sender == 0 (kernel:userland/capsule_driver_rtl8169/src/server/runner.rs:45) and the single kept slot (rx_batch.rs:58-61) can be evicted only by the two stack services.

## Routes tried

1. Looked up whether driver.rtl8169_0 is held at the kernel: it is a card in the table at kernel:src/services/registry/nics.rs:46, so callers_of returns the card stack (kernel:src/services/registry/held.rs:53-59) and the list is net.core and net.l2 (kernel:src/services/registry/held_cards.rs:23-39). This stops any other capsule.
2. Tried to send by name: the send path calls caller_may_reach, and endpoint_admits passes only a caller that owns a listed endpoint (kernel:src/syscall/microkernel/ipc/send_address.rs:53-57, kernel:src/services/registry/peers_check.rs:54-63, kernel:src/services/registry/held_gate.rs:31-40). Refused.
3. Tried to send by process id or by the driver's reply endpoint: both pass through the inbox-wide gate, which applies the list of every endpoint the driver serves (kernel:src/syscall/microkernel/ipc/send_to_pid.rs:44-50, kernel:src/services/registry/peers_inbox.rs:29-34, kernel:src/services/registry/held_gate.rs:51-58, kernel:src/services/registry/addressed.rs:33-39). Refused.
4. Tried to claim a listed name at run time: only five net.* names can be claimed, and only by a capsule spawned from the system namespace (kernel:src/syscall/microkernel/ipc/register_allowed.rs:25-44). No route.
5. Tried injecting a reply into the driver: a reply needs a pending call that the driver made, and the driver does not call arbitrary capsules. No route.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
