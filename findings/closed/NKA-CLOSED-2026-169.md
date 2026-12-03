# NKA-CLOSED-2026-169: The boot framebuffer marker writes ten rows without checking the handoff height

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | boot framebuffer |
| Location | kernel:src/kernel_core/init/framebuffer/marker.rs:27-39; kernel:src/kernel_core/init/framebuffer/frame.rs:57-74; kernel:src/kernel_core/init/framebuffer/init.rs:48,71 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that paint_mapped_marker checks only the width, then writes ten rows, so a handoff framebuffer with a height below 10 is written past stride times height.

## Why it is not a finding

The observation is true at the commit: frame() accepts any height of 1 or more, the marker gets no height (init.rs:71), and it writes rows 0 to 9 once width is at least 580 (the candidate's figure of 420 was wrong). Only whoever writes the boot handoff framebuffer fields can reach it: the loader, boot media or firmware. No capsule, syscall, device or network route reaches init_framebuffer_from, which runs once in early init. The effect is a boot page fault or a constant colour written to the physical range the loader named. No chosen data, no leak, no privilege. Anyone who controls the handoff already controls the kernel's environment. It is worth fixing as a robustness note: pass the height and return when it is under 10.

## Routes tried

1. Searched for a height check in frame(), the init function and the marker: none.
2. Checked whether page rounding absorbs the overrun: not in every case, since the overrun can reach 9 times the stride plus 2320 bytes (kernel:src/memory/mmio/manager/core/map.rs:39-42).
3. Checked that the later loader refusal check does not run before this call.
4. Checked callers for a capsule or device route: none.
5. Compared with the published findings list: nothing similar.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
