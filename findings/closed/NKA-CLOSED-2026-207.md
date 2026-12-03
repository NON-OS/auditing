# NKA-CLOSED-2026-207: The WOFF2 font header builder overflows 16-bit arithmetic when a font declares 4096 or more tables

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (WOFF2 font decoding) |
| Location | kernel:userland/capsule_browser/src/browser/fonts/sfnt_header.rs:13-35; kernel:userland/capsule_browser/src/browser/fonts/woff2/sfnt.rs:33-38; kernel:userland/capsule_browser/src/browser/fonts/woff2/directory.rs:40-63 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The sfnt header builder computes the search range and range shift in 16-bit arithmetic. A WOFF2 font with 4096 or more tables overflows it, which would abort the capsule in a checked build or produce an inconsistent header otherwise.

## Why it is not a finding

The defect is real and a page can reach it: sfnt_header.rs truncates (range * 16) to 16 bits and multiplies (num as u16) * 16 in 16 bits, and the WOFF2 directory accepts thousands of custom table tags. It has no security effect found. The capsule builds in release with no overflow checks, so the multiply wraps and only the search range and range shift fields of the rebuilt header are wrong. The table count itself is written correctly, no reader of those fields was found in the font code, and the table directory entries are correct, so the face is either parsed or rejected on other grounds. The older WOFF path caps the count at 64 and is not affected. It is a robustness note worth fixing: compute in wider integers and cap the table count, which also removes a quadratic duplicate scan the refuter noted.

## Routes tried

1. Checked reachability of 4096 or more tables: yes, zero-length tables are allowed and each entry costs only a few bytes, far under the body cap.
2. Checked the arithmetic: truncation and 16-bit overflow are real.
3. Checked for an abort: the shipped release build has no overflow checks, so it wraps instead.
4. Searched the font code for readers of the wrapped fields: none found.
5. Checked the WOFF1 path: it caps the count at 64.
6. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
