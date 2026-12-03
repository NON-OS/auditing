# NKA-CLOSED-2026-019: The aarch64 SMMU map function does not validate the physical address, but no capsule can choose it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 IOMMU (SMMUv3 driver) and DMA broker |
| Location | kernel:src/arch/aarch64/iommu/smmu/pgtable.rs:42-47; kernel:src/arch/aarch64/iommu/smmu/pgtable.rs:62; kernel:src/arch/aarch64/iommu/smmu/encode/pte.rs:23; kernel:src/memory/iommu/reserved/admit.rs:37-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The aarch64 SMMU backend map function does not check the physical address: bits above 47 are dropped by the descriptor mask and the offset add is unchecked, so a capsule might get a device a different frame than approved, or panic the kernel.

## Why it is not a finding

The backend facts hold (kernel:src/arch/aarch64/iommu/smmu/pgtable.rs:42-47 checks only alignment and encodability, and pte.rs:23 masks to 48 bits). But every caller of the domain map passes a physical address the kernel chose: DMA grants use frames from the kernel pool, the MSI doorbell page comes from the device tree, imported surfaces use kernel frames, reserved ranges pass kernel:src/memory/iommu/reserved/admit.rs:37-48 which checks the end and the containing reserved region, and the in-kernel DMA allocator uses its own region. A capsule supplies only a device id, a length and flags, so it cannot reach a value near 2^64 or above 2^48.

## Routes tried

1. Looked for a capsule controlled physical address through the DMA map call: it comes from the kernel frame pool.
2. Checked the MSI doorbell: a device tree value, one page.
3. Checked imported surfaces: runs of kernel allocated frames.
4. Checked reserved ranges: end and region bounds are checked, so the add cannot overflow, but there is no width check against 2^48.
5. Checked the in-kernel DMA allocator: a kernel allocated region.
6. A firmware described region at or above 2^48 would be mapped with the high bits dropped and no error. Boot media already defines the memory map, so this is outside the capsule adversary and was not tested.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
