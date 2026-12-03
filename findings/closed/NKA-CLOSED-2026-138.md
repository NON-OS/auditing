# NKA-CLOSED-2026-138: Legacy PCI config accessor has no lock around the address and data port pair, but the module is never called

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 PCI configuration access |
| Location | kernel:src/arch/x86_64/pci/config_core.rs:32-44; kernel:src/arch/x86_64/pci/config_helpers.rs:27-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said the legacy PCI config read and write functions write the address port and then access the data port with no lock, so concurrent accesses could interleave and hit the wrong register.

## Why it is not a finding

The observation is true for this module. The read and write sequences use no lock or interrupt guard (kernel:src/arch/x86_64/pci/config_core.rs:32-44; kernel:src/arch/x86_64/pci/config_helpers.rs:27-48). It has no security effect because the module has no caller (reached only through kernel:src/arch/nonos_boot.rs:22,32, whose init_early is never called), and the live accessor serialises the pair with a mutex held across the address write and the data access, including the read-modify-write (kernel:src/drivers/pci/config/transport/legacy/dword.rs:29-63). It is a code-quality note worth fixing: delete the unused accessor or route it through the locked transport.

## Routes tried

1. Looked for callers of the unlocked accessor outside its module: none.
2. Read the live legacy transport and found its port lock taken per access and across read-modify-write.
3. Checked other users of the address and data ports: the SMM hardware helper is in a module with no caller.
4. Checked for a duplicate among published findings: none matched.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
