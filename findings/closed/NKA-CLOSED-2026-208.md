# NKA-CLOSED-2026-208: A WebP image can make the decoder reserve about 29 MB for Huffman groups before reading any

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_browser (WebP lossless decoder) |
| Location | kernel:userland/capsule_browser/src/browser/image/webp/meta.rs:36-38; kernel:userland/capsule_browser/src/browser/image/webp/decode_image.rs:35-41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

In the lossless WebP decoder the number of Huffman groups comes from the largest value in the attacker's meta image and is used as a vector capacity before any group is read, so a small file can reserve about 29 MB.

## Why it is not a finding

The observation is true at the commit: meta.rs:36-38 returns the maximum group value plus one, up to 65,536, and decode_image.rs:38 calls Vec::with_capacity with it before reading a group. The reservation is bounded at about 29 MB (65,536 groups of about 440 bytes), is freed when the group read fails on a short stream, and stays under the capsule's fixed 96 MiB heap, so on its own it aborts the capsule only if the heap is already nearly used by some other path. No memory corruption, leak or privilege results. It is a robustness note worth fixing: check the group count against the remaining input and use a fallible reservation. The refuter also noted a related, larger question about the cache bits value, which is outside this case and was not confirmed.

## Routes tried

1. Looked for a bound of the group count by meta image size or remaining input: none exists before the reservation.
2. Checked whether the reservation is fallible: it is not, a failure aborts the capsule.
3. Checked whether 29 MB alone exhausts the heap: it does not, given the 96 MiB heap and the 16 MiB raster store, so pressure from another path would be needed.
4. Checked whether the reservation accumulates: it is freed on failure, and decodes looked synchronous, though several in flight was not tested.
5. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
