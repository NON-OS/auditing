# NKA-CLOSED-2026-030: The boot memory manager does not reject overlapping handoff regions, but nothing initialises or allocates from it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | boot memory manager (unused module) |
| Location | kernel:src/memory/boot_memory/manager/setup.rs:36-59; kernel:src/memory/boot_memory/manager/validate.rs:36-53; kernel:src/memory/boot_memory/manager/api.rs:27-55 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The boot memory manager builds its regions from the loader handoff and never checks that they overlap, so an Available range overlapping kernel or hardware regions could hand out frames inside them.

## Why it is not a finding

The missing overlap check is real (kernel:src/memory/boot_memory/manager/validate.rs:36-53), but the manager is installed only through boot_memory::init (kernel:src/memory/boot_memory/manager/api.rs:27-42), which nothing outside the module calls, and allocation returns NotInitialized until then (api.rs:48,54). The init_boot_memory function that was first suspected is a different function that calls the live memory init (kernel:src/arch/init_boot_memory.rs:17-23). The live allocator builds from the handoff memory map.

## Routes tried

1. Searched for a caller of boot_memory init and allocate functions: none in the kernel.
2. Checked re-exports and glob imports of the module: none.
3. Checked the live allocator: it does not use this module. Whether it handles overlapping entries from a malformed handoff is a different claim and was not assessed.
4. Not run: nothing was built or booted.

## Evidence

Checked independently of the original write-up: yes.

- Read the code and searched callers at the audited commit; nothing was built or run.
