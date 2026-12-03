# NKA-CLOSED-2026-022: VT-d invalidation queue enable can leave a ring page set with no status page, but no path enables the same queue twice

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 IOMMU (VT-d) invalidation queue |
| Location | kernel:src/arch/x86_64/iommu/unit/queue/enable.rs:40-48; kernel:src/arch/x86_64/iommu/unit/queue/enable.rs:61; kernel:src/arch/x86_64/iommu/unit/queue/submit.rs:37-39; kernel:src/arch/x86_64/acpi/parser/other/unit_base.rs:60-62 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

If the second page allocation in the invalidation queue enable fails, the ring page stays set and the status page stays zero, so a later enable of the same unit would skip allocation and build wait descriptors that make the unit write to physical address 0.

## Why it is not a finding

The intermediate state can arise (kernel:src/arch/x86_64/iommu/unit/queue/enable.rs:47 can fail after :46 succeeded, with live false), but the effect needs a second enable on the same slot and none exists. The only caller runs once per unit during bring-up, and a duplicate or overlapping unit base is refused (kernel:src/arch/x86_64/acpi/parser/other/unit_base.rs:60-62), so slots are distinct. Every consumer refuses while the queue is not live (kernel:src/arch/x86_64/iommu/unit/queue/submit.rs:37-39), so a zero status page is never put into a descriptor.

## Routes tried

1. Looked for a second call of the queue enable (resume, hotplug, retry): none.
2. Tried a duplicate DRHD base to reuse a slot: refused as overlapping another unit.
3. Tried a submit to a queue that is not live: refused with NotPresent.
4. Checked interrupt remapping driving the queue: it may run with that queue not live, and a submit then gets NotPresent. The remapping initialisation was not read further.
5. Not run: nothing was built or booted.

## Evidence

Checked independently of the original write-up: yes.

- Read the code and searched callers at the audited commit; nothing was built or run.
