# NKA-CLOSED-2026-176: The MMU map and protect walks do not test the huge page bit, but nothing calls them

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory MMU module |
| Location | kernel:src/memory/mmu/mmu/mapping/page.rs:38-83; kernel:src/memory/mmu/mmu/protection.rs:51-75; kernel:src/memory/mmu/mmu/mapping/range.rs:50-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that the MMU functions map_single_page and update_page_entry follow present PDPT and PD entries as lower level tables without testing the huge page bit, so a 2 MiB or 1 GiB entry would have the block's memory treated as a table.

## Why it is not a finding

The observation is true at the commit: the walks test only that the entry is present. It has no effect because no syscall, capsule or boot path calls them. The mapping and protection functions are called only inside src/memory/mmu/mmu itself (kernel:src/memory/mmu/mmu/api.rs:29-38; range.rs:24-39; protection.rs:21-34). The other code uses only functions that do not walk or write page tables (kernel:src/kernel_core/init/entry/init_vm_and_protection.rs:41-46). No trait or function pointer exposes the methods. The unchecked arithmetic in range.rs:50-56 and the leaked upper level frames on failure are in the same dead code. It is worth deleting the module or adding the checks.

## Routes tried

1. Searched all of src for the mapping and protection function names outside the module: only definitions and internal calls.
2. Checked for a trait object or function pointer route: the MMU is a concrete struct, none found.
3. Compared with the published findings list: the paging manager item k074-c1 has the same pattern in a different module, and it is also closed as informational, so this is not a duplicate.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
