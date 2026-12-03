# NKA-CLOSED-2026-244: Nym service health, exit and timing status requests answer any caller holding the network capability

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Nym mixnet capsule, request handlers |
| Location | kernel:userland/capsule_net_nym/src/server/handlers/health.rs:26-35 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Three read-only requests of the Nym service answer any sender with no check in the handler, which discloses the bound gateway address, a directory exit entry and the cover-traffic schedule to other capsules.

## Why it is not a finding

True at the commit: the dispatcher sends these three requests straight to handlers that take no authorization (kernel:userland/capsule_net_nym/src/server/handlers/dispatch.rs:25-50, health.rs:26-36, kernel:userland/capsule_net_nym/src/server/handlers/get_exit.rs:31-49, kernel:userland/capsule_net_nym/src/server/handlers/timing_status.rs:36-53), while the setters call the admin check (kernel:userland/capsule_net_nym/src/server/handlers/gateway.rs:26-29). The reach is narrower than the claim says. The kernel admits a sender to this service only if it holds the Network capability (kernel:src/services/registry/policy.rs:26-38 and 49-52). What is returned is public directory data, the gateway the machine already connects to, and the state of the client's own cover clock. A capsule that holds Network is already a full user of the same service and could fetch the directory itself. Turning the cover tick time into a correlation would need that capsule to also observe or shape traffic off the machine, which was not shown. If these should stay private to the settings interface, gate the detail behind the admin check.

## Routes tried

1. Kernel gate. The Network capability is required to send to this service. This narrows who can ask but does not stop the claim.
2. Handler gate. None on these three requests, as claimed.
3. Asked whether the returned data is secret from such a caller. The exit entries are public directory data, the gateway address is already visible to anyone holding Network, and the cover schedule needs an extra observation channel to be useful.
4. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
