# NKA-CLOSED-2026-118: aarch64 nanosecond clock and delay helpers stop advancing once the counter is large, but nothing calls them

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 generic timer clock |
| Location | kernel:src/arch/aarch64/timer/clock.rs:20-34; kernel:src/arch/aarch64/timer/delay.rs:19-32 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said current_time_ns multiplies the counter by 1e9 with saturation, so after a few minutes of counter time it freezes, and delay_ns would then loop forever.

## Why it is not a finding

The arithmetic is true at the commit: kernel:src/arch/aarch64/timer/clock.rs:25 computes count.saturating_mul(1_000_000_000) / freq, and kernel:src/arch/aarch64/timer/delay.rs:19-24 would spin forever on a frozen value. It has no security effect because no code path calls these functions. A search of the source found no caller of current_time_ns, current_time_us or delay_* on aarch64 outside the timer module; the delay_ms caller in kernel:src/drivers/pci/config/power.rs:55 uses the x86 timer in kernel:src/sys/timer/delay.rs, and the aarch64 wait helpers compare tick deltas. No attacker input is involved, only elapsed counter value. It is a latent code-quality bug worth fixing, or the unused functions could be deleted.

## Routes tried

1. Searched for direct callers on aarch64: none.
2. Checked the glob re-export in kernel:src/arch/mod.rs:109-110 and kernel:src/arch/aarch64/mod.rs:61: the name is exported but never used.
3. Checked the name collision with the x86 delay_ms used by the PCI power code: it is a different function.
4. Checked the other aarch64 time sources (counter reads and tick deltas): they do not use clock.rs.
5. Noted that the counter counts from power-on, not kernel start; this does not change reachability.
6. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
