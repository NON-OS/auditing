# NKA-CLOSED-2026-064: netvsc driver: pages told to the host as consecutive page numbers are one contiguous grant

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | netvsc driver capsule, DMA grants and the kernel DMA broker |
| Location | kernel:userland/capsule_driver_netvsc/src/setup/grants.rs:27-46, kernel:src/hardware/broker/dma/map/alloc.rs:22-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the netvsc driver builds its GPADL page list as consecutive page numbers from one device address without a contiguity or alignment check, so if a coherent grant were not physically contiguous the host would be told frames that are not the grant's.

## Why it is not a finding

Every coherent DMA grant is one physically contiguous run, so consecutive page numbers from its device address name the grant's own pages. alloc_and_zero allocates physically contiguous frames (kernel:src/hardware/broker/dma/map/alloc.rs:22-38) from take(), which uses alloc_contiguous or a pool run (kernel:src/hardware/broker/dma/map/take.rs:34-46). The device address is either the physical start or one fresh IOVA range mapped linearly over that run (kernel:src/hardware/broker/confine/map.rs:35-55). The driver also refuses a grant shorter than requested or with an unaligned device address (kernel:userland/capsule_driver_netvsc/src/setup/grants.rs:32-35), and the user address is not an input to pfns (grants.rs:43-46).

## Routes tried

1. Traced physical contiguity through the allocation path: one start and length per grant, freed by start and page count.
2. Traced the device address for the unconfined and the confined case: both keep consecutive page numbers inside the grant.
3. Checked user address alignment: it is not used to build the page list.
4. Checked a short grant: it is refused and given back.
5. Not checked: whether a VMBus device is ever given an IOVA address. If it were, the host would be told IOVA page numbers instead of guest physical ones, which would be a function fault and not this claim.

## Evidence

Checked independently of the original write-up: yes.

- The sweep read the cited code and wrote the claim from it; nothing was run.
- An independent check re-read the cited code at the audited commit and tried the routes listed above; nothing was built or run, and the result is from reading the code.
