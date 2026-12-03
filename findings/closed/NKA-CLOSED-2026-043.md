# NKA-CLOSED-2026-043: Class super chain walked by recursion with no cycle check

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule tree-walk script interpreter |
| Location | kernel:userland/capsule_browser/src/browser/js/interp/class_ctor.rs:32-35 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

find_ctor and copy_methods recurse along the __super__ entry, which lives in an ordinary object map. A script that made a class its own super would cause unbounded recursion and a stack overflow.

## Why it is not a finding

The code defect is real as described, but the tree-walk interpreter that contains it is never given page code at this commit. Page scripts run in QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48). The only script world built is inert and empty (kernel:userland/capsule_browser/src/browser/js/world.rs:42-51), the interpreter's two entry points need state that only an earlier interpreter run creates (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and no JavaScript parser exists to feed it. Whether a script could write the __super__ entry was not settled, because no page code reaches the interpreter.

## Routes tried

1. Followed the page script path: scripts go to the QuickJS engine at kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48, not to the tree-walk interpreter.
2. Checked the only script world ever built, which is empty and inert: kernel:userland/capsule_browser/src/browser/js/world.rs:42-51.
3. Checked the two exported entry points into the interpreter: pump_timers returns at once on empty timers (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and deliver_net needs state that only an earlier interpreter run creates.
4. Looked for a JavaScript parser, a lexer or any other caller that could feed the interpreter or the regex engine: none found; the js module exports only deliver_net, pump_timers, plan, next_ready, PageScript and World (kernel:userland/capsule_browser/src/browser/js/mod.rs:20-27).
5. Tried a page script of the form class A{}; A.__super__ = A: it runs in QuickJS, whose classes do not use these maps.
6. Looked for other callers of class_instantiate outside the interpreter: none, since the js module does not export it.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- The code facts hold: recursion gated only by contains_key at class_ctor.rs:32-35 and the same at kernel:userland/capsule_browser/src/browser/js/interp/class_methods.rs:29-32. Fix direction: add a depth cap, or remove the unused interpreter.
