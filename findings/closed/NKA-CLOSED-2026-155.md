# NKA-CLOSED-2026-155: Driver validation helpers accept high addresses as device memory and protect PCI configuration only by exact offset

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | driver security validators |
| Location | kernel:src/drivers/security/mmio.rs:28-40, kernel:src/drivers/security/pci.rs:44-48, kernel:src/drivers/security/constants.rs:29-36, kernel:src/drivers/security/dma.rs:56-59 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

validate_mmio_region treats any page-aligned address at or above 4 GiB as device memory, the PCI config write filter refuses only five exact offsets, and the DMA page count is computed without an overflow check.

## Why it is not a finding

The observation is true at the commit: is_high_mmio has no upper bound and no RAM test (kernel:src/drivers/security/mmio.rs:32), only offsets 0x04, 0x0C, 0x0D, 0x3C and 0x3D are protected (kernel:src/drivers/security/constants.rs:29), and the page count addition is unchecked (kernel:src/drivers/security/dma.rs:58). It has no security effect at this commit because no code outside src/drivers/security calls these validators (only the re-export at kernel:src/drivers/mod.rs:28-31), and the live paths use stricter checks: the PCI broker allowlist refuses BAR writes (kernel:src/hardware/broker/pci/allowlist.rs:17-27) and the MMIO broker refuses RAM and kernel image ranges (kernel:src/hardware/broker/mmio/map.rs:55). The DMA validator part is the same dead-code observation as an earlier survived informational item. Two notes worth fixing: delete the unused module or test physical addresses against the memory map, and correct the documentation lines that present these validators as driver protections.

## Routes tried

1. Confirmed each of the three validator weaknesses by reading.
2. Searched the whole repository for callers outside the module: only the re-export, documentation, a host proof crate that tests a range helper, and the project's unreachable list.
3. Compared with the live broker paths and confirmed they do not use these validators and are stricter.
4. Checked for a duplicate: the DMA validator part overlaps an earlier closed informational candidate, and no published finding covers it.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer re-read the cited code at the commit. The check was code reading and nothing was run against the kernel.
