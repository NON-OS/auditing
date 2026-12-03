# NKA-CLOSED-2026-049: The e1000 network driver serves any sender but the kernel admits only the wired network stack to its inbox

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | e1000 network driver capsule, IPC server |
| Location | kernel:userland/capsule_driver_e1000/src/server/runner.rs:43-73; kernel:src/services/registry/nics.rs:41-43; kernel:src/services/registry/held_cards.rs:23-33 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The e1000 driver acts on every request from any nonzero sender pid with no capability or allowlist check, so a less-trusted capsule able to message the driver could inject or steal frames on the wired card.

## Why it is not a finding

The driver has no caller check of its own (it drops only sender 0), but the kernel refuses every send into driver.e1000_0 unless the sender owns net.core or net.l2. The card is listed as a wired card in kernel:src/services/registry/nics.rs:41-48, card_callers maps every wired card to the list ["net.core", "net.l2"] (kernel:src/services/registry/held_cards.rs:23-33), and endpoint_admits requires the caller to own one of the listed endpoints (kernel:src/services/registry/held_gate.rs:31-40). The driver's own lack of a sender check is a defence-in-depth gap only, since it relies on the kernel gate alone (the runner drops only sender 0 at kernel:userland/capsule_driver_e1000/src/server/runner.rs:45).

## Routes tried

1. Send by name (IPC send and call): the caller must pass caller_may_reach, which refuses unless endpoint_admits finds that the caller owns one of the listed endpoints (kernel:src/services/registry/peers_check.rs:54-61; kernel:src/services/registry/held_gate.rs:31-40). Stopped.
2. Send by pid or to another endpoint of the same process: caller_may_write_inbox applies the same list to every endpoint the process serves (kernel:src/services/registry/peers_inbox.rs:29-34; kernel:src/services/registry/held_gate.rs:51-58). Stopped.
3. Claim a listed endpoint name at run time: system names are reserved, so a capsule cannot register as net.core or net.l2 (kernel:src/syscall/microkernel/ipc/register_allowed.rs:31). Not read line by line beyond that check.
4. Reply-path injection: redirect_reply only redirects to the sender's own reply inbox or to a caller recorded by a pending reply, so it cannot address the driver's service inbox. Not a route.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Not checked: whether net.core or net.l2 forward caller-chosen frames to the card unfiltered, which is a network stack question.
- No booted run showed the refusal.
