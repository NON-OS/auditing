# NKA-CLOSED-2026-211: The clock capsule's tab hit test divides by zero if the window width is below 4

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_clock (tab bar) |
| Location | kernel:userland/capsule_clock/src/clock/tabs.rs:41-52; kernel:userland/app_skeleton/src/runner/min_size.rs:28-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The clock's tab hit test computes w = width / 4 and then x / w. For a width below 4 the divisor is zero and the division panics.

## Why it is not a finding

The missing guard is true at the commit: tabs.rs:45-46 divides by width / 4 with no zero check, and an integer division by zero panics in every build profile. It has no security effect because no untrusted party can make the clock's content width smaller than 4. The width comes from the app skeleton's own window binding, which raises every requested size to a floor of at least 300 pixels (min_size.rs:28-46), and the clock opens at 360. Only a display narrowed under an already placed window could give a smaller width, and that is a user or driver action, not an attacker route. If it ever happened, the clock capsule would exit (the panic handler exits with status 134) and nothing else would be affected. It is a robustness note worth fixing: return no tab when the width is below 4 and clamp x.

## Routes tried

1. Traced the width source: the paint sets it from the content sub-buffer of the window, with saturating border subtraction.
2. Checked the resize floor: resize and place requests pass through a floor of at least 300 pixels.
3. Checked the only way under the floor: the display bound wins over the floor, which needs a display narrowed under a window, a trusted party action; whether the window manager re-places windows on a mode change was not traced.
4. Checked the initial state: the width starts at 360.
5. Checked the event route: events come from the runner's input path, and an outside party was not shown able to inject into it.
6. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
