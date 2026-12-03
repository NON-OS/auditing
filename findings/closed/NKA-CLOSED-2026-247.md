# NKA-CLOSED-2026-247: Settle capsule keeps one held release that more than one admitted caller can page or replace

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Settle capsule, release fetch |
| Location | kernel:userland/capsule_nox_settle/src/handlers/fetch.rs:45-53 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The release fetch stores one global held document and pages it by hash with no sender check, so a second caller could page it or replace it while the first caller is paging.

## Why it is not a finding

True at the commit, by design (comment at fetch.rs:17-22 says one release is held). Only the capsules registered as the store application and the market index may send the release request, and the payment capsule may also page (kernel:userland/settle_proto/src/callers.rs:33-36 and 70-71). Every other sender is refused at kernel:userland/capsule_nox_settle/src/server/dispatch.rs:33-41. The held document is public release data that is hash-checked before it is held (fetch.rs:40-43), so paging it discloses nothing. The only effect is that one of those named system capsules could make the other's next page fail until it fetches again, which is a functional interference, not a security effect. It is a robustness note: key the held release by sender and hash, as the escrow answer already is.

## Routes tried

1. Read the caller tables and confirmed the release request is limited to two names and paging to three.
2. Checked whether the content is sensitive. It is public and hash-verified before use.
3. Compared with the escrow answer, which is bound to the asking process and buyer key (kernel:userland/capsule_nox_settle/src/handlers/fetch_escrow.rs:44-62).
4. Looked for a path for an unprivileged capsule to send these requests. None found.
5. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
