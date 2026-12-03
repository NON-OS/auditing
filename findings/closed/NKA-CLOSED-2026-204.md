# NKA-CLOSED-2026-204: Dom::attach cycle check stops after 512 ancestors (same root cause as NKA-2026-106)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule DOM tree |
| Location | kernel:userland/capsule_browser/src/browser/dom/attach.rs:19-45 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that Dom::attach refuses a move that would make a node its own ancestor but walks at most 512 parents before it stops looking, so a deeper chain lets a script create a parent loop.

## Why it is not a finding

This is the same root cause as NKA-2026-106, which adds the uncapped recursive walker that makes the loop matter. The observation is true at the commit: attach loops while hops are below MAX_ANCESTRY of 512 and falls through to reparent the node when the cap ends the walk (kernel:userland/capsule_browser/src/browser/dom/attach.rs:19-45), so a chain deeper than 512 allows a cycle. On its own it has no effect; the candidate did not show any walker that loops on it, and the effect comes from the recursion in collect_text (kernel:userland/capsule_browser/src/qjs_dom/text.rs:26-33), which is covered by the other finding. The only reach is a page script in the browser capsule, and the harm is limited to that capsule. The fix is to make attach refuse the move when the walk ends on the cap.

## Routes tried

1. Re-read attach.rs at the commit; the hop cap and the fall-through are as the candidate described.
2. Checked an independent examination of the same root cause, which traced the text collection recursion as the reachable effect and found no cap on it.
3. Compared with published findings by content; the HTML tree builder finding is a different path, and the cycle case is covered by NKA-2026-106.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
