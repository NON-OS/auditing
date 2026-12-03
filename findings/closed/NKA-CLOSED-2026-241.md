# NKA-CLOSED-2026-241: Nym directory reader range-checks the mix layer after narrowing it to one byte

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Nym mixnet capsule, directory parsing |
| Location | kernel:userland/capsule_net_nym/src/directory_sync/api/node.rs:50-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The node-record parser reads the mix layer as a 64-bit number and narrows it to one byte before testing that it is 1 to 3, so a layer value such as 259 is accepted as layer 3.

## Why it is not a finding

The observation is true at the commit: the range test at node.rs:50-56 runs on the narrowed byte, so 257, 258 and 259 pass as 1, 2 and 3. It has no security effect. The only party that can place a value in the record is whoever answers the directory request, which the client reaches over a TLS connection whose certificate chain is checked against the configured host before the request is written (kernel:userland/capsule_net_nym/src/directory_sync/https.rs:21-31). That party can already write a plain 3 in the same record, and it already controls every other field of the record, such as the address, the port and the packet key. No local capsule, device or ordinary network peer supplies this value. It is a robustness note worth fixing: check the 64-bit value before narrowing it, and bound the layer lookup to the role object.

## Routes tried

1. Looked for a second range check on the 64-bit value. There is none, and the unit tests only try the value 7.
2. Asked whether the narrowing gives the controlling party anything new. It does not, because that party can write the layer it wants directly, and the layer is not covered by any signature or second source the client checks.
3. Asked whether a node operator could supply the layer. The layer is assigned by the network, and an operator able to declare one could declare 3 anyway. The live directory service was not contacted.
4. Noticed that the layer lookup scans from the role key to the end of the record and not only inside the role object (kernel:userland/capsule_net_nym/src/directory_sync/api/field.rs:54-78). The same party controls the record, so this changes nothing.
5. Checked the list of published findings for the same issue. The sibling port truncation is a separate item and this one is not published.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
