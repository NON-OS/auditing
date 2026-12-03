# NKA-CLOSED-2026-042: Comparator-less array sort is quadratic and not charged to the step budget

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule tree-walk script interpreter |
| Location | kernel:userland/capsule_browser/src/browser/js/interp/array_sort.rs:39-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The insertion sort without a comparator does two string conversions per comparison and never advances the step counter, so a large reverse-ordered array would keep the browser capsule busy for a very long time.

## Why it is not a finding

The code defect is real as described, but the tree-walk interpreter that contains it is never given page code at this commit. Page scripts run in QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48). The only script world built is inert and empty (kernel:userland/capsule_browser/src/browser/js/world.rs:42-51), the interpreter's two entry points need state that only an earlier interpreter run creates (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and no JavaScript parser exists to feed it. Had it been reachable, the effect would be a long stall of the browser capsule.

## Routes tried

1. Followed the page script path: scripts go to the QuickJS engine at kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48, not to the tree-walk interpreter.
2. Checked the only script world ever built, which is empty and inert: kernel:userland/capsule_browser/src/browser/js/world.rs:42-51.
3. Checked the two exported entry points into the interpreter: pump_timers returns at once on empty timers (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and deliver_net needs state that only an earlier interpreter run creates.
4. Looked for a JavaScript parser, a lexer or any other caller that could feed the interpreter or the regex engine: none found; the js module exports only deliver_net, pump_timers, plan, next_ready, PageScript and World (kernel:userland/capsule_browser/src/browser/js/mod.rs:20-27).
5. Checked the timer route (timers stay empty) and the script fetch route (net_active is never set without a prior interpreter run: kernel:userland/capsule_browser/src/browser/fetch/land/land_js.rs:34-35, kernel:userland/capsule_browser/src/browser/fetch/launch/launch_js.rs:49-50).
6. Checked whether the harness feature compiles the js module: it compiles render modules only (kernel:userland/capsule_browser/Cargo.toml:20-24).

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- The code facts hold: nested loop at array_sort.rs:39-45, budget read at :46-48, default order at :54-67 without a tick. Fix direction: tick in the comparator, or remove the unused interpreter.
