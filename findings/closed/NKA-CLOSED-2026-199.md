# NKA-CLOSED-2026-199: The ACPI capsule's SMBIOS reply can be longer than the 512 bytes its own protocol comment states

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_acpi (SMBIOS service reply) |
| Location | kernel:userland/capsule_acpi/src/server/smbios_wire.rs:26-44; kernel:userland/capsule_acpi/src/server/protocol.rs:61-62; kernel:userland/capsule_acpi/src/server/reply.rs:69-71 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The SMBIOS reply of the ACPI capsule is built from nine length-prefixed strings with no size cap, so with maximal strings it reaches about 545 bytes, more than the 512 byte maximum the protocol file says one message fits.

## Why it is not a finding

The arithmetic is true at the commit: smbios_wire.rs:26-44 writes nine fields with a one-byte length each, each text field is at most 64 bytes, and a four-byte status is added, so the worst case is about 545 bytes against MAX = 512 at protocol.rs:62. It has no security effect. The format stays self-consistent because every length fits in a byte, the builder only grows a vector, and the 512 limit bounds the capsule's own receive buffer for requests. No client of this operation exists at the commit: the only caller the policy admits is the desktop shell service, and the desktop shell capsule has no ACPI client, and the other ports clients are not admitted to this operation. The string content comes from the firmware table author. The worst case for a future 512-byte client would be a truncated reply. It is a documentation or robustness note worth fixing: correct the comment or cap the reply.

## Routes tried

1. Searched userland for receivers of the SMBIOS operation: the desktop shell capsule has no ACPI client, and the capsules that talk to the ACPI service are not admitted to this operation.
2. Checked memory handling in the builder: a growing vector, every length at most 64 so the byte cast does not truncate, no raw pointer code.
3. Checked the kernel side: the reply carries the whole vector and the kernel limit is far above 512, so nothing depends on it.
4. Checked the quirks reply that has the same missing cap: it is built from a static table, so its size is fixed at build time.
5. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
