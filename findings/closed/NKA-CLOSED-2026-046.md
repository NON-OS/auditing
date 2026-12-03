# NKA-CLOSED-2026-046: Self-containing array string conversion recursion sits in an interpreter that page content cannot reach

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule JS interpreter, value conversion |
| Location | kernel:userland/capsule_browser/src/browser/js/interp/to_str.rs:34-37 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The interpreter's to_str converts an array by mapping over its elements with no depth limit or visited set, so a page script doing a.push(a) followed by String(a) could recurse until the capsule stack is exhausted and the capsule aborts.

## Why it is not a finding

The code statement is true: the array arm maps to_str over its elements with no guard (kernel:userland/capsule_browser/src/browser/js/interp/to_str.rs:36). The candidate's own open question, whether the interpreter is the engine chosen for a page, resolves against it: page scripts are evaluated by QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48), the World is World::empty (kernel:userland/capsule_browser/src/browser/fetch/commit_html.rs:58), the js module is private (kernel:userland/capsule_browser/src/browser/mod.rs:39) and the interpreter has no source parser. No page content can drive to_str.

## Routes tried

1. var a=[]; a.push(a); String(a) in a page script: it runs in QuickJS (kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48), which has its own handling of cyclic arrays; not read.
2. Looked for callers of the interpreter's to_str outside the interpreter: none, it is visible only inside the private interp module.
3. Timer and fetch callbacks into the interpreter: stopped as for the regex case, there is no outside seed (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:29-32).

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Shared reachability analysis with the sibling candidates on the interpreter and its regex engine.
- The page-visible behaviour of QuickJS was not read.
