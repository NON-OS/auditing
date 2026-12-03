# NKA-CLOSED-2026-178: The paging manager install and remove walkers do not test the huge page bit, but no caller reaches a block leaf

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory paging manager |
| Location | kernel:src/memory/paging/manager/mapping/install.rs:45-59; kernel:src/memory/paging/manager/mapping/remove.rs:41-60; kernel:src/memory/paging/manager/mapping/install_in_asid.rs:52-62; kernel:src/memory/paging/manager/mapping/remove_in_asid.rs:47-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that install_mapping, remove_mapping and their address space variants follow present PDPT and PD entries without testing the huge page bit, so an address under a 1 GiB or 2 MiB leaf would make them write into ordinary memory.

## Why it is not a finding

The observation is true at the commit for the walkers read: they test only presence. It has no reachable trigger. After boot, block leaves remain only in the direct map slot (kernel:nonos-bootloader/src/paging/map_directmap.rs:29-38), and the low identity map is removed (kernel:src/arch/x86_64/paging/clear_low_half.rs:42-57). Kernel text and the per CPU guard pages use 4 KiB leaves (kernel:nonos-bootloader/src/paging/map_kernel_text.rs:53; kernel:src/arch/x86_64/gdt/percpu_guards.rs:28-30). The windows that the kernel callers use (MMIO, DMA, per CPU stacks, heap) are outside that slot, and user half tables are built by the manager with 4 KiB leaves only. The in_asid variants were not read line by line by the refuter. The refuter did not trace the address sources of two allocators back to their windows. It is a missing defensive check worth adding: return an error when the huge bit is set, as the sibling walker already does (kernel:src/memory/paging/manager/protection/pte/descend.rs:51,58).

## Routes tried

1. Checked where block leaves exist after boot: only the direct map slot.
2. Checked the callers and the address windows they use: none is in the direct map slot.
3. Checked the user half: only 4 KiB leaves are built, and no capsule route puts a block under a user address.
4. Checked the guard page route named by the candidate: the guards are 4 KiB leaves, so it cannot occur.
5. Compared with the published findings list: the MMU module item k072-c2 has the same pattern elsewhere and is closed as informational, so this is not a duplicate.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
