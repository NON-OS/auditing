# NKA-CLOSED-2026-040: Array reduce indexes the array with a stale length so a shrinking callback panics

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule tree-walk script interpreter |
| Location | kernel:userland/capsule_browser/src/browser/js/interp/array_reduce.rs:41-54 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

array_reduce takes the length once and then indexes with a panicking index. A callback that pops items would make the index out of range and panic the browser capsule.

## Why it is not a finding

The code defect is real as described, but the tree-walk interpreter that contains it is never given page code at this commit. Page scripts run in QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48). The only script world built is inert and empty (kernel:userland/capsule_browser/src/browser/js/world.rs:42-51), the interpreter's two entry points need state that only an earlier interpreter run creates (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and no JavaScript parser exists to feed it. Had it been reachable, the effect would be an index panic ending the capsule (panic = abort), with no memory corruption.

## Routes tried

1. Followed the page script path: scripts go to the QuickJS engine at kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48, not to the tree-walk interpreter.
2. Checked the only script world ever built, which is empty and inert: kernel:userland/capsule_browser/src/browser/js/world.rs:42-51.
3. Checked the two exported entry points into the interpreter: pump_timers returns at once on empty timers (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and deliver_net needs state that only an earlier interpreter run creates.
4. Looked for a JavaScript parser, a lexer or any other caller that could feed the interpreter or the regex engine: none found; the js module exports only deliver_net, pump_timers, plan, next_ready, PageScript and World (kernel:userland/capsule_browser/src/browser/js/mod.rs:20-27).
5. Checked whether a borrow held across the callback would stop the pop: the borrow at array_reduce.rs:53 is a temporary, and the step budget check at :55 runs after the callback.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- The code facts hold: length taken at array_reduce.rs:41, plain indexing at :48 and :53, callback run between reads at :54. Fix direction: use a checked get, or remove the unused interpreter.
