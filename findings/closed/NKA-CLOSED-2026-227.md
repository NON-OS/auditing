# NKA-CLOSED-2026-227: Entropy capsule has no sender check, one fixed reply inbox, a reseed operation that discards its input, and raw hardware random output

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | entropy capsule (capsule_entropy) |
| Location | kernel:userland/capsule_entropy/src/server/runner.rs:31-43; kernel:userland/capsule_entropy/src/server/handlers/reseed.rs:26-39; kernel:userland/capsule_entropy/src/pool/record_reseed.rs:21-23; kernel:userland/capsule_entropy/src/pool/source/x86_64.rs:29-43 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The entropy capsule never looks at who sent a request, sends every reply to one fixed kernel inbox, accepts a reseed request but throws the bytes away, and serves raw hardware random numbers with no mixing or health test. The candidate suspected this could confuse the kernel client or weaken seeding.

## Why it is not a finding

The observation is true at the commit: the server reads only the message length (runner.rs:31), the reseed handler only bumps a counter (reseed.rs:37, record_reseed.rs:21-23), and the only source is the CPU random instruction (x86_64.rs:29-43). It has no security effect. The reply is not always sent to the kernel inbox: a request made as a call is answered to its caller by the kernel redirect (kernel:src/syscall/microkernel/ipc/send_redirect.rs:36-43). The kernel client accepts a reply only when the request id and generation match the one outstanding ask and the status and length are right (kernel:src/security/entropy_capsule/client/ask.rs:44-58), so stray replies change nothing. The kernel never sends the reseed operation, and the capsule's bytes are only one input to the kernel seed, credited for at most 16 of 32 bytes (kernel:src/crypto/util/rng/entropy/credit.rs:21-28), alongside other CPU sources. The worst case is a flooded reply inbox that drops the capsule's bytes from a seed, which leaves seeding from the CPU sources. The sender check and the dead reseed operation are code quality and robustness points worth fixing.

## Routes tried

1. Checked whether a reply to the fixed inbox reaches the right party: call style requests are redirected to the caller, only one way requests land in the kernel inbox.
2. Checked whether stray replies can confuse the kernel client: it matches request id and generation, so no wrong reply is accepted.
3. Checked a flood of one way requests filling the kernel reply inbox: at most the capsule bytes are missing from a seed, which is then built from the other CPU sources, and the sender already needs IPC.
4. Checked a forged reply sent straight to the kernel reply inbox: an addressed send goes to the entropy process instead.
5. Checked whether the reseed operation is used by the kernel: no sender found.
6. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
