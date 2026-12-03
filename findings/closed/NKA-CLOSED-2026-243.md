# NKA-CLOSED-2026-243: Nym reply payload is opened with a stream cipher and no authentication tag at the capsule layer

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Nym mixnet capsule, reply handling |
| Location | kernel:userland/capsule_net_nym/src/reply/open.rs:40-54 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A reply fragment is decrypted with counter-mode encryption under a one-use reply key and no authentication tag, so a party on the path could flip chosen plaintext bits if the layers below do not detect tampering.

## Why it is not a finding

The absence of a tag at this layer is true at the commit (open.rs:40-54, and the forward direction at kernel:userland/capsule_net_nym/src/payload/build.rs:44-45). The mix-hop route in the claim is stopped by the per-hop wide-block layers, one per hop (kernel:userland/capsule_net_nym/src/sphinx/payload/seal.rs:20-27), together with the zero-prefix check in the padding (kernel:userland/capsule_net_nym/src/sphinx/payload/pad.rs:27-51). A change by an earlier hop randomises the whole block, so no chosen flip survives. The one party left is the remote gateway the capsule is bound to, because it removes the last layer. It could flip bits only where it knows the plaintext, with no memory corruption and no privilege gained. The client to gateway link is authenticated and replay-gated (kernel:userland/capsule_net_nym/src/server/handlers/recv_accept.rs:25-43), and an inner TLS stream would detect the change. For cleartext streams the exit already has full write access to the content. This is how the reply format is designed. If integrity against the bound gateway is wanted, add an authentication tag end to end, or document that integrity relies on the inner protocol.

## Routes tried

1. Mix-hop tampering. The wide-block layers and the zero-prefix check stop a chosen flip from an earlier hop.
2. Gateway tampering. Not refuted: the gateway can flip known plaintext, but gains nothing it did not already have and cannot touch memory.
3. Known-structure abuse, turning a data reply into a reply-block request by flipping the type byte. Possible only for a hostile gateway, and bounded by the same limits as the related top-up note.
4. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
