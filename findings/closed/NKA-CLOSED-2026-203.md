# NKA-CLOSED-2026-203: Background-position offsets in the browser capsule can overflow a 32-bit integer when negated

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (CSS engine) |
| Location | kernel:userland/capsule_browser/src/browser/css/bg_url/pos_parts.rs:44-45,62; kernel:userland/capsule_browser/src/browser/css/calc/number.rs:22-56; kernel:nonos-mk/capsule.mk:133,205-212; kernel:userland/capsule_browser/Cargo.toml:41-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A four-value background-position with a huge negative length, such as -1e999px, becomes the smallest 32-bit integer after a saturating float cast, and the code then negates it or subtracts it from 1000. That overflows, which would abort the capsule if overflow checks were on.

## Why it is not a finding

The arithmetic is true at the commit: tok() casts the length to i32 at pos_parts.rs:62 with no finiteness or range check, and the four-value arm at pos_parts.rs:44-45 computes the negation and the 1000 minus. It has no security effect in the shipped build. The capsule is built on its own by cargo build --release (capsule.mk:205-212) with no overflow flag (capsule.mk:133), and its release profile (Cargo.toml:41-46) does not turn checks on, so the value wraps and only a background image moves. The root setting that enables overflow checks belongs to the kernel package, not to this capsule. Only an overflow-checked build, which the make files do not produce, would abort the capsule, an availability effect on that one capsule. It is a robustness note worth fixing: reject non-finite or out-of-range values in tok() as the offset parser does, and use saturating operations.

## Routes tried

1. Checked for an upstream length cap: the cap applies in the length and offset parsers, not in tok().
2. Checked whether the number parser rejects 1e999: it does not, and the parse gives infinity.
3. Checked that the four-value arm is reachable with edge keywords on different axes: it is.
4. Checked the build flags in all make and cargo config files outside third-party code: none set overflow checks for the capsule, so it wraps rather than aborts.
5. Checked the use of the wrapped value: the add is saturating with a clamped term and no division by it was found; the painting code was not read in full. Nothing was run.
6. Checked the published findings for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
