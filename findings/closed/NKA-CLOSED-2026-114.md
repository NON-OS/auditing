# NKA-CLOSED-2026-114: aarch64 sync_for_device does no cache maintenance for buffers a device will write

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 DMA cache synchronisation |
| Location | kernel:src/arch/aarch64/dma_sync/sync.rs:24-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

On a non-coherent platform the function cleans the cache only for buffers the device reads, so a dirty line on a device-to-memory buffer could be evicted during the transfer and overwrite the device's data.

## Why it is not a finding

The code fact is true at the commit (kernel:src/arch/aarch64/dma_sync/sync.rs:31-33 cleans only when the direction writes to the device, and :34 is a barrier). It has no security effect because no code calls this layer: a search of the kernel source finds no call of the buffer sync methods or the buffer producers outside the DMA module, and the live driver path uses userland capsule helpers that clean every line whatever the direction. The effect, if a kernel driver ever adopted it on a non-coherent part, would be corrupted device input, not a memory corruption effect. It is a robustness note worth fixing: clean for every direction, or remove the unused layer.

## Routes tried

1. Searched for callers of the arch function and of the buffer sync methods outside the DMA module: none.
2. Searched for producers of the buffer type outside the DMA module: none.
3. Read the live capsule path: its aarch64 helper cleans every line before the doorbell regardless of direction.
4. Asked whether dirty lines exist at all: the mapping attributes were not verified in this check.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
