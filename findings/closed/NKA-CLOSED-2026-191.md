# NKA-CLOSED-2026-191: The boot stacks of application processors are mapped back to back with no guard page, but nothing can drive them to overflow

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel SMP bring-up |
| Location | kernel:src/smp/init/stack.rs:22-32; kernel:src/smp/constants.rs:19 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Each application processor's 64 KiB boot stack is mapped directly above the previous one with no unmapped guard page, so an overflow would corrupt the neighbouring stack silently.

## Why it is not a finding

Informational. The observation is true at the commit: allocate maps every page of PERCPU_STACK_SIZE of 64 KiB at base plus cpu id times that size with nothing skipped (kernel:src/smp/init/stack.rs:22-32; kernel:src/smp/constants.rs:19), and the GUARD_PAGES constant in kernel:src/memory/layout/constants/percpu.rs is not used there. But this stack carries only the AP entry, bring up, the idle loop and interrupt frames, none of whose depth a capsule controls. Capsule syscalls and preemption run on separate per-process kernel stacks that have a guard page. So nothing is gained. Adding a guard page per slot is a defence in depth fix.

## Routes tried

1. Confirmed the layout from the stack allocator and constants.
2. Traced what runs on the stack: entry, go live and the idle loop, which switches to the task's own stack for work.
3. Looked for a recursion on attacker input on that path and found none; not every interrupt vector's stack table assignment was checked.
4. Found no other overflow detector.
5. Checked that this is not a duplicate of the published findings on process kernel stacks or user guard pages.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
