# NKA-CLOSED-2026-182: The foreign death notice queue has no length cap, but only the trusted Linux personality can grow it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel foreign process supervision |
| Location | kernel:src/process/foreign/notice.rs:35,45-48,51-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The global queue of death notices for foreign guests has no bound and is drained only by the supervisor's own wait call, so a supervisor that never waits could grow kernel heap without limit.

## Why it is not a finding

Informational. The observation is true at the commit: post pushes onto the global NOTICES vector with no cap (kernel:src/process/foreign/notice.rs:45-48), and the live guest cap MAX_GUESTS of 1024 (kernel:src/process/foreign/room.rs:33) counts live guests only. But a supervisor exists only for a holder of the ForeignExec capability (kernel:src/syscall/contract/cap_table/mk_device.rs:65-80), and the only shipped holder is the trusted Linux personality capsule. A guest program cannot stop the drain, which happens in the supervisor's own wait call, and each death costs a full process creation. Growth needs the trusted supervisor to stop waiting, so nothing is gained by an untrusted party. A per-supervisor cap on the queue would be a sensible robustness fix.

## Routes tried

1. Confirmed there is no cap on the queue in post.
2. Checked that MAX_GUESTS bounds live guests only and there is no per-supervisor notice count.
3. Checked the capability gate for the foreign syscalls and found that a non-holder cannot become a supervisor.
4. Checked that the producer posts only for a thread's own signal death and that the drain removes one notice per wait; whether the Linux personality always waits was a userland property not read.
5. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
