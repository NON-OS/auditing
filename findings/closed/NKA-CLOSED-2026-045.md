# NKA-CLOSED-2026-045: Regex parser and emitter recursion without a depth cap sits in browser code that page content cannot reach

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule JS interpreter, regex engine |
| Location | kernel:userland/capsule_browser/src/browser/js/regex/parse_atom.rs:50-62; kernel:userland/capsule_browser/src/browser/js/regex/compile.rs:35-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The regex parser and emitter in the browser capsule's own interpreter recurse once per nesting level of a pattern with no depth cap, so a page script building a pattern of tens of thousands of opening parentheses could overflow the capsule stack and abort it.

## Why it is not a finding

The code statement is true: parse_group calls parse_alt with no depth counter (kernel:userland/capsule_browser/src/browser/js/regex/parse_atom.rs:50-62). The attacker chain is false at this commit. Page scripts run in QuickJS, not in the tree-walk interpreter: the engine is evaluated at kernel:userland/capsule_browser/src/browser/fetch/land/scripts.rs:48 and the only World built is World::empty at kernel:userland/capsule_browser/src/browser/fetch/commit_html.rs:58. The js module is private (kernel:userland/capsule_browser/src/browser/mod.rs:39) and js::regex is private to js and used only by the interpreter (kernel:userland/capsule_browser/src/browser/js/mod.rs:18-28). The interpreter has no JavaScript source parser, so nothing a page supplies can reach its regex code.

## Routes tried

1. A page builds a long run of opening parentheses and calls new RegExp: the call is handled by QuickJS, not by js/regex. QuickJS itself was not read.
2. Looked for callers of the js/regex parser outside the interpreter: none.
3. Timer and fetch callbacks into the interpreter: pump_timers returns at once when the timer list is empty (kernel:userland/capsule_browser/src/browser/js/interp/pump_timers.rs:29-32), and the net path needs state that only an earlier interpreter run creates, so there is no outside seed.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Shared reachability analysis with the sibling candidates on the interpreter and its regex engine.
- The page-visible behaviour of QuickJS was not read.
