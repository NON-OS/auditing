# NKA-CLOSED-2026-242: The nym service binds one global destination, so the first client locks out the others (same bug as an earlier informational case)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nym mixnet capsule |
| Location | kernel:userland/capsule_net_nym/src/server/handlers/set_destination.rs:36-48; kernel:userland/capsule_net_nym/src/server/reap.rs:36-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that the nym service keeps a single global destination slot, so the first session to bind a destination makes every other capsule OP_SET_DESTINATION return busy while replies are delivered to that one session.

## Why it is not a finding

This duplicates an earlier candidate with the same mechanism, lines and effect, kept as informational. The observation is true at the commit: once any session holds a destination, another caller without one gets E_BUSY (kernel:userland/capsule_net_nym/src/server/handlers/set_destination.rs:39-46), and the comment says this is deliberate because a pushed message carries no session id. Reach is narrower than the candidate said: sending to net.nym needs the Network capability (kernel:src/services/registry/policy.rs:26-38), so it is a denial of service among Network holders, and reaping closes only sessions whose owner is dead (kernel:userland/capsule_net_nym/src/server/reap.rs:36-48). No memory or confidentiality effect was found. It is a design limit worth fixing by keying replies to the session that sent the request. No NKA id was assigned to the earlier case.

## Routes tried

1. Looked for a per-client check in the handler; the busy rule counts sessions of all owners.
2. Looked for a caller gate in the handler and in the kernel; the kernel requires the Network capability and the handler adds nothing.
3. Looked for eviction of a live holder; reaping removes only sessions of dead owners.
4. Compared with published findings by content; the nym starvation finding NKA-2026-071 is a different path in the server loop.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
