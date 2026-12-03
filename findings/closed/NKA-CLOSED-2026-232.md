# NKA-CLOSED-2026-232: Memfd size is recorded without a cap or a signed range check

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/file/calls/falloc/memfd.rs:37-47; kernel:userland/capsule_linux/src/linux/file/calls/size/truncate/by_fd.rs:43-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A guest can set the recorded size of a memory backed file to a very large number through fallocate or ftruncate, where Linux would refuse with a file too big error. The candidate suspected later size arithmetic could be abused.

## Why it is not a finding

The observation is true at the commit: fallocate only refuses a wrap of offset plus length (memfd.rs:37) and stores the larger end (memfd.rs:45-47), and ftruncate stores the length as given (by_fd.rs:43-46). It has no security effect. Every consumer of the size was traced: stat reports it, with a block count that can wrap for huge sizes only in the guest's own stat result (kernel:userland/capsule_linux/src/linux/file/meta/statbuf/shape.rs:52-54); seal checks are plain comparisons; seek does not apply; mapping does not use the size, and no allocation is sized from it; the hole punch loop writes only into the guest's own memory. Refusing sizes above the signed maximum with the file too big error, as Linux does, is a compatibility fix worth making.

## Routes tried

1. Looked for an allocation sized from the recorded size: none.
2. Looked for arithmetic on the size that crosses into another process or the kernel: none, only the block count wraps in the guest's own stat.
3. Checked the Wayland pool sizes: they come from the protocol request, not the file entry.
4. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
