# NKA-CLOSED-2026-141: Unchecked time arithmetic in the x86_64 time module would abort on overflow, but no caller can supply the values

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 time module |
| Location | kernel:src/arch/x86_64/time/timer/hpet.rs:86; kernel:src/arch/x86_64/time/timer/tsc.rs:62,70; kernel:src/arch/x86_64/time/timer/sleep.rs:29-46; kernel:src/arch/x86_64/time/rtc/unix.rs:44-52 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said several functions in the x86_64 time module multiply or add values in u64 without checks, and because the release profile traps overflow, a large input would halt the kernel.

## Why it is not a finding

The observation is true at the commit. The arithmetic at the cited sites is unchecked and the release profile traps overflow (kernel:Cargo.toml:1633,1641). It has no security effect because none of the cited functions has a caller outside kernel:src/arch/x86_64/time/. The delay wrappers (kernel:src/arch/x86_64/time/api_time.rs:30-42,75-82) are not used, the one delay_ms caller found uses a separate timer module with a constant (kernel:src/drivers/pci/config/power.rs:55), and kernel:src/time/mod.rs:17-41 is a separate implementation. The hot clock read uses u128 and saturating subtraction (kernel:src/arch/x86_64/time/timer/time.rs:22-31). The unix_to_datetime year overflow needs timestamps near 2e12 seconds that nothing supplies, and a capsule cannot steer the RTC because the port broker refuses windows over ports 0x70 and 0x71 (kernel:src/hardware/broker/pio/window.rs:23,30). If a later caller passed a syscall-derived duration the result would be a kernel abort, not memory corruption. It is a robustness note worth fixing: use checked or u128 arithmetic and refuse a zero frequency, or delete the uncalled functions.

## Routes tried

1. Read every cited site and confirmed the arithmetic is unchecked as claimed.
2. Searched src, the bootloader and userland for callers of hpet_to_ns, tsc_to_ns, ns_to_tsc, hrtimer_after_ns, init_with_freq, set_unix_timestamp and the delay and sleep wrappers: none.
3. Checked whether crate::time forwards to this module: it does not.
4. Checked a capsule route to the RTC ports: refused by the port broker.
5. Checked for a duplicate: none. A related reachable item in the same file was judged separately.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
