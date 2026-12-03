# NKA-CLOSED-2026-245: Nym client sends reply-block top-ups to a recipient named by the far end

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Nym mixnet capsule, reply-block top-up |
| Location | kernel:userland/capsule_net_nym/src/server/handlers/top_up.rs:42-105 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A reply of the reply-block request type carries a recipient and an amount chosen by the far end, and the client builds that many reply blocks and sends them to the named recipient and not to the session's bound destination.

## Why it is not a finding

True at the commit: the request is decoded at kernel:userland/capsule_net_nym/src/reply/message.rs:37-61, the answer is built in kernel:userland/capsule_net_nym/src/server/handlers/top_up.rs:42-105, and there is no comparison with the session destination. It gives no gain. Only a holder of one of the session's unspent reply blocks can send such a message, because the reply must open under a held one-use key (kernel:userland/capsule_net_nym/src/reply/open.rs:40-54). Reply blocks are bearer tokens, so the exit can already hand them to any third party that can then reply into the session, and steering a top-up there gives that party nothing more. The cost is bounded: the amount is clamped to 20 to 100 (kernel:userland/capsule_net_nym/src/surb/budget.rs:53-59 and 105-108), and sending goes through a shared queue that refuses when full and is released by the sending clock (top_up.rs:123-125). The recipient field matches the reference reply format as far as the reviewer knew, which was not checked against reference code. It is a hardening note: refuse or rewrite a recipient that differs from the session destination, and rate-limit answers.

## Routes tried

1. Looked for a recipient check in the answer path. None exists, as claimed.
2. Asked who can send the request. Only a holder of a matching reply block, or the bound gateway by flipping a genuine reply.
3. Measured the cost by reading the code: it is clamped per answer and limited by the sending clock. It was not measured at run time.
4. Compared with the reference reply format from protocol knowledge, not from code.
5. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
