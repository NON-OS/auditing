# NKA-CLOSED-2026-039: Self-containing script array recurses without bound in string conversion

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule tree-walk script interpreter |
| Location | kernel:userland/capsule_browser/src/browser/js/interp/to_str.rs:36 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A script that pushes an array into itself and converts it to a string would recurse until the native stack is exhausted, because to_str and join have no depth or cycle check.

## Why it is not a finding

The code defect is real as described, but the tree-walk interpreter that contains it is never given page code at this commit. Page scripts run in QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48). The only script world built is inert and empty (kernel:userland/capsule_browser/src/browser/js/world.rs:42-51), the interpreter's two entry points need state that only an earlier interpreter run creates (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and no JavaScript parser exists to feed it. Had it been reachable, the effect would be a stack fault at the unmapped guard page (kernel:src/kernel_core/process_spawn/user_stack.rs:17-29,86) ending the capsule, not memory corruption.

## Routes tried

1. Followed the page script path: scripts go to the QuickJS engine at kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48, not to the tree-walk interpreter.
2. Checked the only script world ever built, which is empty and inert: kernel:userland/capsule_browser/src/browser/js/world.rs:42-51.
3. Checked the two exported entry points into the interpreter: pump_timers returns at once on empty timers (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and deliver_net needs state that only an earlier interpreter run creates.
4. Looked for a JavaScript parser, a lexer or any other caller that could feed the interpreter or the regex engine: none found; the js module exports only deliver_net, pump_timers, plan, next_ready, PageScript and World (kernel:userland/capsule_browser/src/browser/js/mod.rs:20-27).
5. Checked whether a depth counter or guard page would bound the effect anyway: eval_expr.rs:39-40 counts evaluator depth only, and the stack has a guard page.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- The code facts hold: to_str maps over array items with no cycle check (to_str.rs:36), join does the same (js/interp/array_query.rs:33-37), and push stores a shared reference so an array can contain itself (js/interp/array_mutate.rs:29-36). Fix direction: add a guard, or remove the unused interpreter.
