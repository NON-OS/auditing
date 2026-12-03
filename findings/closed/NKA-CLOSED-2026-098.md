# NKA-CLOSED-2026-098: The seal state's nonce reuse at counter exhaustion cannot occur, because the only caller drops the output on error and the counter cannot reach the limit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | sealing library and shield note log |
| Location | kernel:userland/shield_core/src/store/append.rs:19-25 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the sealing state seals first and advances its counter afterwards, so at the counter limit it returns an error but leaves usable ciphertext in the output, and a caller that uses the output despite the error would reuse a nonce.

## Why it is not a finding

The order is as stated: the seal call writes the output first and the checked add comes after (kernel:userland/nonos_seal/src/seal.rs:171-172). But the only non-test caller, the shield note log append, propagates the error before it uses the buffer, and builds and writes the frame only on success (kernel:userland/shield_core/src/store/append.rs:19-33). The counter cannot be brought to the limit either: it comes only from replaying the log, which sets the next counter only after the row authenticates under the store key (kernel:userland/shield_core/src/store/replay.rs:20-27, row failure at line 25), and an authentic row at the limit makes replay itself fail with the exhaustion error (kernel:userland/shield_core/src/store/replay.rs:27). Reaching the limit needs the store key or 2^64 appends.

## Routes tried

1. Searched the whole tree for users of the seal state: only the note log append and the library's own tests (kernel:userland/nonos_seal/src/tests/mod.rs).
2. Tried to set the counter by editing the stored value: a forged row fails authentication (kernel:userland/shield_core/src/store/replay.rs:25).
3. Considered 2^64 seals in one process: not feasible.
4. Noticed but did not settle, and not part of this claim: replay takes the next counter from the last row rather than the highest (kernel:userland/shield_core/src/store/replay.rs:27), so a party who can write the store file might append a copy of an earlier authentic row and cause later appends to reuse nonces. This needs a check of who may write the store path, whether applying a row twice is idempotent, and whether the frame decoder stops a counter that goes backwards.
5. Checked the published findings and closed cases for a duplicate: none.
6. Remaining hazard for a future caller: the API leaves ciphertext in the output on error. The fix would check that the counter can advance before sealing, and replay would refuse a counter that does not go up.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
