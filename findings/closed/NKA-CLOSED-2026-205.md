# NKA-CLOSED-2026-205: Unchecked integer sums in the browser capsule's computed-style helpers

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (DOM style facts and measurement) |
| Location | kernel:userland/capsule_browser/src/browser/dom/style_facts.rs:195,208,209,214; kernel:userland/capsule_browser/src/browser/dom/measure.rs:47-49; kernel:userland/capsule_browser/src/browser/css/parse_px.rs:22,30 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The helpers behind getComputedStyle add padding, border and rectangle values with plain operators before widening, so a page might choose values whose sum overflows the type.

## Why it is not a finding

The padding and border sums cannot overflow: padding goes through a parser that rejects any length above 100000 px (parse_px.rs:22,30) and border widths are capped at 32 px, so the largest sum is about 200 thousand, far under the 32-bit limit. The two signed rectangle sums (style_facts.rs:214, measure.rs:47-49) could wrap in principle, though this was not shown reachable. Even if they did, the shipped capsule build has overflow checks off, so a wrap only gives a wrong pixel value to the same page's own script. No index, slice or allocation size is derived from these sums, so there is no memory effect, leak or privilege. It is a robustness note worth fixing: do the rectangle arithmetic in 64 bits or with saturating operations.

## Routes tried

1. Traced the padding and border producers to their caps and found the sums bounded.
2. Checked the rectangle sums: layout uses saturating terms in places, so values near the limit are not excluded, but a wrap was not proven reachable.
3. Checked the build profile: the capsule builds standalone in release with no overflow checks, so a wrap does not abort.
4. Checked where the results go: a formatted string and a number for formatting, not an index or size.
5. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
