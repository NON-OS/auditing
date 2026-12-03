# NKA-CLOSED-2026-234: Pack index buffer is leaked on every table reload in the Linux capsule

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule package store (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/file/store/pack/load.rs:45-47; kernel:userland/capsule_linux/src/linux/file/store/pack/table.rs:58-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Loading a package pack leaks its header and index buffer for the life of the process, and the table is dropped and reloaded on each put and remove, so a long installer run could exhaust its heap.

## Why it is not a finding

The observation is true at the commit: the buffer is leaked so the index can borrow it (load.rs:45-47) and dropping the table does not free it (table.rs:58-60). It has no security effect. The reload is triggered only by install code (put, remove) and once per run process at start, so a guest program in a run process cannot drive it. In an installer process the worst case is that the process runs out of its fixed heap and aborts, the install fails and can be retried, and no other capsule is affected. Keeping the buffers owned by the loaded entry so they are freed is a robustness fix worth making. Whether a realistic install reaches the heap limit was not measured.

## Routes tried

1. Looked for a guest driven reload in a run process: none.
2. Looked for repeated family switching: the family is chosen once per process.
3. Looked for effects beyond the installer process: none found.
4. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
