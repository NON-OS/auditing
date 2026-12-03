# NKA-CLOSED-2026-206: Unchecked coordinate arithmetic in the browser capsule's dropdown placement, tab focus and image-input click handlers

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (event handlers) |
| Location | kernel:userland/capsule_browser/src/browser/event/select_list.rs:192-215; kernel:userland/capsule_browser/src/browser/event/tab_focus.rs:47-52; kernel:userland/capsule_browser/src/browser/event/on_page_click.rs:126-133; kernel:userland/capsule_browser/src/browser/event/select_open.rs:59-65 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The dropdown, tab focus and image-input handlers add layout-derived 32-bit coordinates with plain operators, so a page that places an element near the integer limits could cause an overflow, an abort of the capsule or a wrong hit test.

## Why it is not a finding

The plain additions are present at the commit (for example select_list.rs:195-196 and :208). The crash half does not occur in the shipped build, because the capsule is built on its own in release mode with no overflow checks (nonos-mk/capsule.mk:205-212, Cargo.toml:41-46), so a wrap only misplaces a dropdown or skips a scroll. The row lookup is bounded by a length test before use (select_list.rs:214), the scroll target is computed in 64 bits, and the click point values only go into form fields the page itself sees. No memory effect, leak or privilege was found. Whether layout can reach values near the limit was not excluded. It is a robustness note worth fixing: use saturating operations or clamp the rectangles when they are recorded.

## Routes tried

1. Checked the build profile: no overflow checks for this capsule, so no abort from these lines.
2. Checked index use after a wrap: the row index is gated by a length check and a wrapped value lands outside and returns None; the tab focus sum is only a comparison; the click values are page-visible numbers.
3. Checked reachability of extreme coordinates: single lengths are capped at 100000 px, but sums with saturating terms near 2^30 are not excluded.
4. Checked the handlers for raw pointer code and unchecked indexing: none found.
5. Checked the published findings for the same item: no match; the published browser panic item is a different bug.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
