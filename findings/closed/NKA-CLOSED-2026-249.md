# NKA-CLOSED-2026-249: Device proof capsule leaves copies of the device secret in stack slots that its explicit wipes do not cover

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Proof capsule, witness handling |
| Location | kernel:userland/capsule_prove/src/assemble/statement.rs:54-68 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The proof capsule wipes the final copy of the device secret and the witness, but earlier local copies and by-value moves may leave the bytes in memory after the proof.

## Why it is not a finding

The code fact is true at the commit: a local array of the secret words is built at statement.rs:54 and moved into the witness at statement.rs:68, and it is never wiped, while the witness moves through the work item (kernel:userland/capsule_prove/src/app/device.rs:53-54 and kernel:userland/capsule_prove/src/app/proving.rs:41) and only the final holder is wiped (proving.rs:50, kernel:userland/capsule_prove/src/assemble/wipe.rs:26-54). Whether the compiler keeps those moves was not checked. No party is shown that can read the bytes. Frames are zeroed before they go back to the allocator (kernel:src/memory/frame_alloc/manager/alloc.rs:33-37), and a search of the microkernel syscalls found no call that reads another process's memory. Reuse inside the capsule crosses no boundary. It would matter only together with a separate memory-disclosure bug. It is a hygiene note: use a zeroizing type for the secret words.

## Routes tried

1. Followed freed frames. They are zeroed before reuse, so residue does not pass to the next owner. That every user page free goes through that function was not traced end to end.
2. Looked for a call that reads a live capsule's memory. None found.
3. Considered heap reuse inside the capsule. It crosses no boundary.
4. Did not read the inside of the device attestation prover, a crash-dump path or the compiled code.
5. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
