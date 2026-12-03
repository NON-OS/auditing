# NKA-CLOSED-2026-137: Legacy PCI 64-bit BAR sizing restores the wrong high dword, but the module is never called

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 PCI BAR parsing |
| Location | kernel:src/arch/x86_64/pci/device/bars_mem.rs:36-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said sizing a 64-bit memory BAR re-reads the high dword after writing all ones and writes that mask back, leaving the device BAR high half holding the size mask instead of the assigned address.

## Why it is not a finding

The observation is true at the commit. The original high dword is read at line 36 and used only for the recorded base, then all ones are written, the mask is read, the value is read again at line 47 (now the mask) and written back at line 48, and memory decode is not cleared during sizing (kernel:src/arch/x86_64/pci/device/bars_mem.rs:36-48). It has no security effect because parse_mem_bar has no reference outside kernel:src/arch/x86_64/pci/, and that module is reached only through arch::nonos_boot::init_early (kernel:src/arch/nonos_boot.rs:22,32), which has no caller. The live driver uses a different BAR type (kernel:src/drivers/pci/types/device_bars.rs:23), which this case does not judge. If wired in, the result would be a device decoding at a wrong address, a reliability fault started by the kernel with no attacker input. It is a code-quality note worth fixing: write back the value read at line 36 and disable decode while sizing, or delete the module.

## Routes tried

1. Checked whether the original value is restored later in parse_mem_bar: it is not.
2. Searched for callers of parse_mem_bar, parse_io_bar, scan_pci_bus and get_cached_devices outside the module, and for callers of init_early: none.
3. Identified the live PCI stack and confirmed it is separate code.
4. Checked for a duplicate among published findings: none matched.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
