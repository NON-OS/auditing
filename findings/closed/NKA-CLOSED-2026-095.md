# NKA-CLOSED-2026-095: The wallet's rail list decoder always receives at least 12 bytes, because its only caller checks the length first

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | wallet capsule IPC reply decoding |
| Location | kernel:userland/capsule_wallet_nonos/src/wallet/ipc/read_rails.rs:20-25 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the wallet's rail list decoder indexes bytes 8 to 11 of the keyring reply before checking that the buffer holds 12 bytes, so a short reply would panic and abort the wallet capsule.

## Why it is not a finding

The only caller passes a buffer that was already required to hold at least the header length plus 4, which is 12 bytes: the reader refuses a shorter reply (kernel:userland/capsule_wallet_nonos/src/wallet/ipc/read_rails.rs:20-25; header length 8 at kernel:userland/capsule_wallet_nonos/src/wallet/ipc/constants.rs:36). The call helper has already truncated the buffer to the real reply length (kernel:userland/capsule_wallet_nonos/src/wallet/ipc/call.rs:43-53), so the check is on the true length and the index at kernel:userland/capsule_wallet_nonos/src/wallet/ipc/decode_rails.rs:21 is in bounds.

## Routes tried

1. Traced the caller chain: the hydrate step calls the reader and then the decoder (kernel:userland/capsule_wallet_nonos/src/wallet/state/hydrate.rs:34-35). The candidate cited the call helper as the only guard and missed the reader's check. No other caller of the decoder exists.
2. Read the rest of the decoder: each record is checked against the length before indexing (kernel:userland/capsule_wallet_nonos/src/wallet/ipc/decode_rails.rs:24-31), the symbol length fits the 8-byte symbol array, and the rail count bounds the rail array.
3. Looked at who can send the reply: the keyring port found by service lookup (kernel:userland/capsule_wallet_nonos/src/wallet/ipc/lookup_keyring.rs:21-30). A compromised keyring is outside this candidate.
4. Checked the published findings and closed cases for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- Moving the 12-byte check into the decoder would remove its reliance on the caller; not needed at this commit.
