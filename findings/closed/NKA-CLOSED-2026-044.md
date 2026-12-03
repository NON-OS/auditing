# NKA-CLOSED-2026-044: Nested regex quantifiers multiply the emitted program size without a total bound

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule script regex engine |
| Location | kernel:userland/capsule_browser/src/browser/js/regex/emit_repeat.rs:23,34,49 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

emit_repeat caps each quantifier at 1000 but emits the inner expression that many times per level, so a short nested pattern would compile into about 10^9 instructions and exhaust the capsule heap or stall it.

## Why it is not a finding

The code defect is real as described: the per-quantifier cap is 1000 (emit_repeat.rs:23) and nesting multiplies with no total cap. But the regex engine is used only by the tree-walk interpreter, which is never given page code at this commit. Page scripts run in QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48), the only script world is inert and empty (kernel:userland/capsule_browser/src/browser/js/world.rs:42-51), the regex module is private to js (kernel:userland/capsule_browser/src/browser/js/mod.rs:20) and nothing in the QuickJS bridge references it. The claim's precondition that world.rs installs the interpreter is true, but install only binds natives into an environment that no page code runs in.

## Routes tried

1. Followed the page script path: scripts go to the QuickJS engine at kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48, not to the tree-walk interpreter.
2. Checked the only script world ever built, which is empty and inert: kernel:userland/capsule_browser/src/browser/js/world.rs:42-51.
3. Checked the two exported entry points into the interpreter: pump_timers returns at once on empty timers (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:30-33), and deliver_net needs state that only an earlier interpreter run creates.
4. Looked for a JavaScript parser, a lexer or any other caller that could feed the interpreter or the regex engine: none found; the js module exports only deliver_net, pump_timers, plan, next_ready, PageScript and World (kernel:userland/capsule_browser/src/browser/js/mod.rs:20-27).
5. Checked that the regex module is reached only from the interpreter: it is private to js and the QuickJS bridge files do not reference it.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Page regex behaviour is that of QuickJS, which this candidate did not cover and the sweep did not read. Fix direction: count emitted instructions and fail above a fixed cap, or remove the unused interpreter.
