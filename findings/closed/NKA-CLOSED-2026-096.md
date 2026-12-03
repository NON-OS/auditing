# NKA-CLOSED-2026-096: Byte-offset string cuts in the wallet's shield screens only ever see ASCII, because every producer of those strings writes hex or checksummed text

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | wallet capsule shield screens |
| Location | kernel:userland/shield_core/src/ffi/wallet/history.rs:54 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that two painters in the wallet's shield screens cut strings at a byte offset without a character-boundary check, so a multi-byte character from the shield service would panic and abort the wallet capsule.

## Why it is not a finding

The cuts are byte-indexed (kernel:userland/capsule_wallet_nonos/src/wallet/screen/shield/history_rows.rs:45-48; kernel:userland/capsule_wallet_nonos/src/wallet/screen/shield/review_text.rs:26), but every producer of the cut strings writes ASCII. Transaction hashes are hex-encoded from 32-byte arrays (kernel:userland/shield_core/src/ffi/wallet/history.rs:54; kernel:userland/shield_core/src/ffi/wallet/publish_view_follow.rs:13-16). Addresses come from the wallet's own checksummed encoder or the shield's receiving address (kernel:userland/capsule_wallet_nonos/src/wallet/shield/actions_withdraw.rs:47-56,66-69; kernel:userland/capsule_wallet_nonos/src/wallet/shield/fund_order.rs:31). Typed input is ASCII filtered (kernel:userland/capsule_wallet_nonos/src/wallet/screen/shield/key.rs:61-66). No path was found by which chain data, a lander or a network node puts a non-ASCII byte into these fields.

## Routes tried

1. Traced the history transaction field from the wallet's reply parser (kernel:userland/capsule_wallet_nonos/src/wallet/shield/reply_entries.rs:29-58) to the service's state reply (kernel:userland/capsule_shield/src/ops/state_history.rs:23-34) to the stored 32-byte value: hex, so ASCII.
2. Traced the follow transaction (kernel:userland/capsule_shield/src/ops/followed.rs:23-33) to its hex encoding: ASCII.
3. Traced the withdraw address to the wallet's own encoder and the shield's locally derived receiving address (kernel:userland/capsule_shield/src/ops/open_finish.rs:49; kernel:userland/capsule_shield/src/fresh_once.rs:67): not taken from the network.
4. Looked at the wire layer: the field splitter has no ASCII check (kernel:userland/shield_wire/src/values.rs:52-65), but no non-ASCII producer was found upstream.
5. Only a compromised shield service, which is a more trusted peer, could send such a byte, and it would gain only a crash of the wallet screen.
6. Not checked: that the receiving address encoder emits only ASCII (assumed, not read), and whether other functions named short elsewhere in the wallet are the same function.
7. Checked the published findings and closed cases for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- Using checked slicing or an ASCII test before cutting would stop a future non-hex field from aborting the wallet.
