# NKA-CLOSED-2026-177: The copy on write fault handler has three weaknesses that are never reached because no mapping carries the COW flag

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory paging, page fault handling |
| Location | kernel:src/memory/paging/manager/faults/cow.rs:46-73; kernel:src/memory/paging/manager/mapping/map.rs:61-63 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that the copy on write fault handler maps an unzeroed frame if translation fails, leaks a frame if mapping fails, and decides from a record keyed by address only, so a read only page in another space could be promoted to writable.

## Why it is not a finding

The observation is true at the commit for all three items: the fall through with no copy, the leak on a map error and the key with no address space id. It has no security effect because the handler fails closed first. No mapping record carries PagePermissions::COW: the flag is set only by its own constant and cow.rs (kernel:src/memory/paging/constants/permissions.rs:24; kernel:src/memory/paging/types/permissions/flags.rs:32), the constructors never set it (kernel:src/memory/paging/types/permissions/convert.rs:50-68), and the only from_bits caller ANDs existing bits (kernel:src/memory/paging/manager/protection/update.rs:47). So the check at cow.rs:48 always returns UnhandledPageFault and the capsule is ended (kernel:src/interrupts/handlers/exceptions/page_fault.rs:52-53). The code after it, and the cross space promotion, never run. The fork path that would make such faults has no caller (kernel:src/process/address_space/fork.rs:21-40). Freed frames are also zeroed (kernel:src/memory/frame_alloc/manager/alloc.rs:33-34), though not every free path was checked. It is worth removing the dormant branch or fixing it before it is enabled.

## Routes tried

1. Searched all producers of the COW flag: none sets it.
2. Checked the fork path: it clears the writable bit but sets no COW record, and has no caller. A write fault would fail closed and kill the writer.
3. Checked the address only key: it can promote a page only when the record has COW, and none does.
4. Checked frame contents: freed frames are zeroed on the path read.
5. Compared with the published findings list: nothing matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
