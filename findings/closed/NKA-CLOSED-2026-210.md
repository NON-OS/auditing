# NKA-CLOSED-2026-210: Plain 32-bit arithmetic in the browser capsule's grid track sizing can overflow on page-chosen sizes

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (grid layout) |
| Location | kernel:userland/capsule_browser/src/browser/layout/boxmodel/track_widths.rs:38,40,44,46,47; kernel:userland/capsule_browser/Cargo.toml:41-52; kernel:nonos-mk/capsule.mk:133,205-212 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The grid track width code subtracts and adds page-derived claims and track sizes with plain 32-bit operators, so extreme sizes could overflow and abort or wrap, and a large gap could make the gap sum negative.

## Why it is not a finding

The plain operations are present at the commit (track_widths.rs:44 subtracts, and :46 and :47 add) and the operands can plausibly reach large values, so an overflow was not excluded. It has no security effect in the shipped build: the capsule is built in release mode with no overflow checks (capsule.mk:205-212, Cargo.toml:41-52), so it wraps in ordinary checked Rust and gives a wrong layout of the attacker's own page, with no memory or cross-capsule effect. The division at :46 and :47 is guarded because the loop runs only over a non-empty set. A wrapped span start at :38 could in principle make a range start above its end, but was not shown reachable because spans come from small parsed integers. It is a robustness note worth fixing: use saturating operations at those lines.

## Routes tried

1. Checked whether the shipped build aborts on overflow: it does not, the capsule's profile does not enable checks and the root setting belongs to the kernel package.
2. Checked whether operands reach the limits: contributions saturate and margins can be negative, and a large gap casts to a negative number, so the subtraction can overflow; this was not excluded.
3. Checked for division by zero: the loop body runs only when the content set is non-empty.
4. Checked the span addition on usize: not traced to a cap, not shown reachable.
5. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
