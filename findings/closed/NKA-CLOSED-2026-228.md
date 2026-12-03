# NKA-CLOSED-2026-228: Input router caches the compositor process id and never clears it after a failed send

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | input router capsule (capsule_input_router) |
| Location | kernel:userland/capsule_input_router/src/clients/compositor/cursor_update.rs:22-40; kernel:userland/capsule_input_router/src/clients/wire/send_to.rs:24-28 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The input router looks up the compositor process id once, keeps it forever, and does not clear it when a send fails. The candidate suspected cursor updates could go to a stale or reused process id.

## Why it is not a finding

The observation is true at the commit: the id is stored once and never reset (cursor_update.rs:22-34), and the failed send result is ignored, while the display size client resets its slot on failure (kernel:userland/capsule_input_router/src/clients/compositor/display_size.rs:20-28). The security effect is nil. After a compositor restart the new compositor just stops getting cursor updates from this path, which is a functional fault. The wrong process half needs the old id to be handed to another process, but ids come from one monotonic counter that skips active ids and wraps only near the top of the 32 bit range (kernel:src/process/core/table/pid_alloc.rs:28-38), so reuse needs about four billion further allocations. Even then only cursor position and visibility would be sent. Clearing the cached id on a failed send, as display size does, is a robustness fix worth making.

## Routes tried

1. Checked the process id reuse policy: one serialized monotonic counter, wrap after the full 32 bit range, no faster route found.
2. Checked what a reused id would receive: only cursor x, y and visibility.
3. Checked the normal restart case: the send to a dead id fails and the cache stays stale, an availability effect on cursor updates only.
4. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
