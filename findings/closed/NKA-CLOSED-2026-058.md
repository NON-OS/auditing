# NKA-CLOSED-2026-058: Display timing write additions cannot wrap because every timing source bounds the fields

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Intel display driver capsule, timing write |
| Location | kernel:userland/capsule_driver_intel_display/src/engine/timing_write.rs:38-46; kernel:userland/nonos_edid/src/base/sound.rs:42-45; kernel:userland/nonos_edid/src/base/dtd.rs:51-52 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

timing_write::write validates sync ranges with unchecked u32 additions, so a mode with unbounded porch or sync fields could wrap, pass the check and program wrong timing registers.

## Why it is not a finding

write() first requires h_total and v_total of at most 8192 (kernel:userland/capsule_driver_intel_display/src/engine/timing_write.rs:42), and those totals are saturating sums (kernel:userland/nonos_edid/src/base/dtd.rs:51-52), so active and blank are each at most 8192. The remaining terms, front porch and sync, are bounded by every constructor of a Detailed timing: EDID DTD fields are 10 and 6 bits, DisplayID fields are 16 bits plus 1, and both are kept only if front plus sync fits inside blanking, using saturating adds (kernel:userland/nonos_edid/src/base/sound.rs:42-45). Register read-back at takeover uses 13-bit fields. So the u32 additions cannot wrap.

## Routes tried

1. Monitor EDID DTD with maximal porches: field widths are small and sound() rejects porches outside blanking.
2. DisplayID 16-bit fields: at most 65536 each, far below u32 limits, and the total check then rejects.
3. Firmware or killed-driver transcoder registers: 13-bit fields with ordering checks in timing::read.
4. Compositor MODE_SET: chooses only width and height, and the timing comes from the monitor's list.

## Evidence

Checked independently of the original write-up: yes.

- The refuter read the cited code at the audited commit and traced the chain; nothing was built or run.
- Side observation, not scored: CVT standard computes h_blank minus h_sync minus back without a check (kernel:userland/nonos_modes/src/cvt/standard.rs:63); by the formula it stays non-negative, not traced further.
