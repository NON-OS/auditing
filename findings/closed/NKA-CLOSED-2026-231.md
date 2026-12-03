# NKA-CLOSED-2026-231: Linux fork leaks a new state kernel guest when copying memory or resuming fails

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule (capsule_linux) and kernel foreign process support |
| Location | kernel:userland/capsule_linux/src/linux/call/spawn/fork_child.rs:40-69; kernel:src/process/foreign/room.rs:33-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

When a Linux guest fork fails after the kernel created the child, the personality returns an error without killing or releasing the child. The candidate suspected leaked children would use up the guest limit and block all later forks of the family.

## Why it is not a finding

The observation is true at the commit: on a failed span copy the function returns an out of memory error with no kill (fork_child.rs:42-49) and on a failed resume only the guest record is removed. The child is not counted by the family's own task limit, and the kernel limit is 1024 guests per supervisor (room.rs:33-38). It has no security effect. Leaked children are torn down when the supervisor ends (kernel:src/process/foreign/clear.rs:21-39). The limit is per supervisor and one personality serves one family, so only the guest's own family is denied forks, and it can already end or starve that family as root. The frames stranded are of the same kind the guest could hold through successful forks, at most about twice as many. Killing and reaping the child on both error paths is a robustness fix worth making.

## Routes tried

1. Looked for cleanup elsewhere in the personality for the stranded child: none found.
2. Checked kernel cleanup: the guests of a supervisor are torn down when it ends, which bounds the leak in time.
3. Checked who is harmed: only the same family, because the guest limit is per supervisor.
4. Checked the memory held: no more than the guest can already make the personality hold.
5. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
