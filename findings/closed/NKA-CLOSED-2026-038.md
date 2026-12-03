# NKA-CLOSED-2026-038: CSS clip-path inset negation and subtraction on unchecked 32-bit values

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | browser capsule CSS clip-path |
| Location | kernel:userland/capsule_browser/src/browser/css/apply/clip_polygon.rs:72 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

For clip-path inset(), the code negates and subtracts i32 values derived from page CSS lengths. A value at the edge of the i32 range could panic in a debug build or wrap in a release build.

## Why it is not a finding

parse_offset bounds the values long before they reach the arithmetic. It rejects non-finite numbers, pixel lengths above 100000 and per-mille values above 10000 (kernel:userland/capsule_browser/src/browser/css/parse_size.rs:47-49). So the negation is in the range -100001 to 100001 and 1000 minus the per-mille term is in -9001 to 11001. The minimum i32 value is not reachable, and a percentage times 10 is at most 10000 (kernel:userland/capsule_browser/src/browser/css/apply/transform_fn.rs:25-31).

## Routes tried

1. Read the clamp in parse_size.rs:36-58: present.
2. Checked the percentage multiply in transform_fn.rs:28: no overflow.
3. Checked the other rel_len callers (apply/transform.rs:46, apply/origin.rs:33, apply/clip.rs:41, clip_polygon.rs:35): same bounded input.
4. Checked the downstream consumer clip_rect.rs:28-29: it uses saturating arithmetic for the per-mille term. The plain add of a box coordinate there is outside this claim and box coordinate bounds were not read.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: optional hardening. Use saturating_neg and saturating_sub at clip_polygon.rs:72.
