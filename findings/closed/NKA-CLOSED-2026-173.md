# NKA-CLOSED-2026-173: The memory encryption page table walker flips the C bit in place on live tables, but it is never run

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | memory encryption |
| Location | kernel:src/memory/encryption/walker/apply_cbit_to_kernel_mappings.rs:23-32; kernel:src/memory/encryption/walker/walk_pt.rs:22-32; kernel:src/memory/encryption/api.rs:30-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that apply_cbit_to_kernel_mappings sets the encryption bit on every present leaf under two top level slots in place, through raw direct map pointers, which would corrupt plaintext data and mark device mappings.

## Why it is not a finding

The observation is true at the commit: the walker follows table entries through the direct map with no size bound and sets the bit on leaves without checking for device mappings or existing plaintext. It has no effect today because the walker has no caller. The only definition and re-exports are in kernel:src/memory/encryption/walker/mod.rs:25 and kernel:src/memory/encryption/mod.rs:38. The boot path only initialises SME, leaves it disabled and returns Pending (api.rs:37-46). The boot message that says the walk is queued (kernel:src/boot/main/init_memory_encryption.rs:27-31) is only a message. The tables walked are owned by the kernel, so no capsule input reaches them. No SME hardware was available and none was needed. It is dead code worth removing or fixing before it is wired up.

## Routes tried

1. Searched for callers of the walker: none outside its own module re-exports.
2. Read the boot path for memory encryption: it does not call the walker.
3. Checked attacker input: the page tables are kernel owned, and a corrupt entry would need a prior kernel write.
4. Compared with the published findings list: nothing on SME.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
