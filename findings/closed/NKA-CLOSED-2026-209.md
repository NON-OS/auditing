# NKA-CLOSED-2026-209: The browser capsule's release profile does not enable overflow checks that the kernel's own profile enables

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (build profile and layout arithmetic) |
| Location | kernel:userland/capsule_browser/Cargo.toml:41-46; kernel:nonos-mk/capsule.mk:133,205-212; kernel:Cargo.toml:1638-1641; kernel:userland/capsule_browser/src/browser/layout/boxmodel/contexts/flex_line.rs:56-68 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The root profile enables overflow checks for the trusted path, and some sibling userland crates opt in, but the browser capsule has its own release profile without them, so plain 32-bit additions in layout wrap silently on page CSS values.

## Why it is not a finding

The build fact is true at the commit: the capsule is its own Cargo root, built by cargo build --release (capsule.mk:205-212) with only a location-detail flag (capsule.mk:133), and its profile (Cargo.toml:41-46) sets abort on panic and no overflow checks, while the root setting at Cargo.toml:1641 belongs to the kernel package. It has no security effect shown or found. A single CSS length is capped at 100000 px, so a wrap needs sums over many items (the DOM allows up to 60 thousand nodes), and the result is a wrong box position in the page's own rendering. With checks on, the same input would abort the capsule, a worse availability outcome. No site was found that feeds a wrapped value into an index or allocation size. It is a policy gap against the project's stated rule rather than a vulnerability: either document the exemption, or turn the layout adds into saturating adds and then enable the checks.

## Routes tried

1. Checked whether one CSS length can reach the integer limit: no, the length cap stops it.
2. Checked whether sums over many items can wrap: plausible, the node cap is above what is needed, with a wrong coordinate as the only effect.
3. Checked whether a wrapped value reaches an index or allocation size at the cited sites: none found; the paint code was not fully traced.
4. Checked whether the root overflow setting applies to the capsule: it does not, the capsule is a separate Cargo root.
5. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
