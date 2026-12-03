# NKA-CLOSED-2026-083: Signals between Linux guests are routed only inside one family, so the missing identity and box check does not cross an app boundary

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_linux signals and process groups (call/signal_send.rs, serve/family_signal_route.rs, serve/pid_map.rs) |
| Location | kernel:userland/capsule_linux/src/linux/call/signal_send.rs:32-39,60-66; kernel:userland/capsule_linux/src/linux/call/signal_post.rs:29-38; kernel:userland/capsule_linux/src/linux/call/session.rs:22-35; kernel:userland/capsule_linux/src/linux/serve/family_signal_route.rs:28-52 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

kill, tgkill and rt_sigqueueinfo are routed across the whole Linux family with no check of the sender's or target's identity or box, and setpgid accepts any group id, so one guest could signal another that must be isolated from it.

## Why it is not a finding

The precondition fails: a family is one launched program plus what it forks and execs, inside one capsule process with one box, and no signal leaves it. route_outbox and taker go only through the family's own guests (kernel:userland/capsule_linux/src/linux/serve/family_signal_route.rs:30-44). The box is the process wide BOX (kernel:userland/capsule_linux/src/linux/boxed/state.rs:61-75), and an exec can only narrow a guest's identity to what both programs allow (kernel:userland/capsule_linux/src/linux/app/identity_exec.rs:31-37). Members of a family therefore signal each other as processes of the same user do on Linux. The claim that setpgid accepts any group id is also not true for declared calls: pid_map translates both setpgid arguments and the kill family's pid arguments, and a number outside the family gets ESRCH before any handler runs (kernel:userland/capsule_linux/src/linux/serve/pid_map.rs:41-63). The one gap left, that setpgid does not check that the group exists in the caller's session, gives a group id that is still a family pid, so it has no security effect.

## Routes tried

1. Cross-family delivery: route_outbox iterates only the family's own guests, so none was found.
2. Guests with different boxes in one family: the box is per process and exec narrows, so none was found.
3. setpgid to a foreign or arbitrary group: pid_map refuses numbers that are not in the family. The missing session check is a conformance gap with no effect across a boundary.
4. Undeclared calls skip translation; a code comment says they are answered EPERM in route_life. That function was not read, and even without translation the delivery still matches only family guests.
5. Duplicate check against the published list: the kernel kill syscall issue is a different bug, and no entry covers this.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
