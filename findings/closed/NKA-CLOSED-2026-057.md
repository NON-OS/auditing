# NKA-CLOSED-2026-057: GGTT settle subtraction cannot underflow because every run lies within the table

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel display driver capsule, GGTT settle |
| Location | kernel:userland/capsule_driver_intel_display/src/engine/settle.rs:60-73; kernel:userland/capsule_driver_intel_display/src/engine/scanout.rs:96-99 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

settle() subtracts next from first.min(total) with u32 arithmetic, which would wrap if a kept or firmware surface run extended past the end of the GGTT, leading to an unmap with a huge count or a driver abort.

## Why it is not a finding

The subtraction at kernel:userland/capsule_driver_intel_display/src/engine/settle.rs:69-70 underflows only for a run starting past the table end, and no run can. Sentinels start at total. The driver's own surfaces are placed below the top and mapped through ggtt::map, which refuses an end past total. Firmware runs are added only when leftover() is false, and leftover compares first plus pages with ours in u64 (kernel:userland/capsule_driver_intel_display/src/engine/scanout.rs:96-99), with ours no larger than total. A larger run takes the plane-disable arm instead. Even if a wrap occurred, unmap refuses first plus count beyond total and a zero count before any write (kernel:userland/capsule_driver_intel_display/src/engine/ggtt.rs:52-55) and the result is ignored.

## Routes tried

1. Firmware or killed-driver plane surface live address too high: leftover is true, the plane is disabled and the run is not added.
2. Huge stride times height truncating the count: the same truncated value is used in leftover and in the runs, so the invariant still holds; real plane fields are too small to truncate.
3. Wrap in release anyway: unmap refuses the oversized range before any write.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Input is device state, not a remote party. No boot.
