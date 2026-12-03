# NKA-CLOSED-2026-167: The EHCI legacy support write window is found by an id byte of 01h and not by the extended capability pointer

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | hardware broker, PCI config write allowlist |
| Location | kernel:src/hardware/broker/pci/quirk_bits/writable.rs:38,54-62; kernel:src/hardware/broker/pci/quirk_bits/legsup.rs:28-38; kernel:src/hardware/broker/pci/allowlist.rs:54-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that for a claimed EHCI function the config write allowlist opens a masked window at any offset above 0x40 that follows a byte of 01h, instead of locating the USB legacy support capability from the EECP field.

## Why it is not a finding

The observation is true at the commit: EECP is never read in quirk_bits, so any 01h data byte outside the standard capability list opens the masks. It has no demonstrated security effect. Only a driver capsule that already holds the live claim on that EHCI function can write (kernel:src/syscall/contract/cap_table/mk_device.rs:38; kernel:src/hardware/broker/pci/ownership.rs:25-37), only the masked bits change, BARs, ids and capability pointers stay refused, and the writes stay in the claimed function's own config space. Whether any real device has such a byte, or whether the bits matter there, needs a hardware dump and was not shown. The refuter also described a code-level walk where setting bit 0 at a genuine register can create a new 01h byte and open the next offsets, but it noted that reserved registers likely read as zero and stop it. This is a precision defect worth fixing: derive the window from EECP.

## Routes tried

1. Checked the gates: the capability and the claim at the current epoch are both enforced, so the writer already owns the device.
2. Searched for any check that ties the 01h byte to the real capability: none, EECP is not read.
3. Traced a self made 01h byte chain at code level; it depends on hardware register behaviour that was not available.
4. Checked that BARs, ids and capability pointers remain refused by the allowlist (kernel:src/hardware/broker/pci/allowlist.rs:54-60).
5. Compared with the published findings list: the DMA without an IOMMU finding is a different issue.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
