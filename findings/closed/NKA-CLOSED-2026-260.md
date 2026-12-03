# NKA-CLOSED-2026-260: Wallet send confirmation depth can wrap on a node-chosen head and block, giving a wrong status only

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_wallet_nonos (send ledger) |
| Location | kernel:userland/capsule_wallet_nonos/src/wallet/send/sent_fate.rs:57-63 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the confirmation count is computed as head minus block plus one, with both numbers supplied by the RPC node the wallet asks, so a node answering a maximum head and a receipt block of zero overflows the final addition.

## Why it is not a finding

The addition is unchecked and a node can supply the values: the number parser accepts sixteen hex digits (kernel:userland/nonos_eth_rpc/src/parse_u64.rs:17-36). But the shipped wallet is built without overflow checks (kernel:userland/capsule_wallet_nonos/Cargo.toml:48-53, built per kernel:nonos-mk/capsule.mk:208-210), so the sum wraps to zero and the payment shows as in a block instead of confirmed (kernel:userland/capsule_wallet_nonos/src/wallet/send/sent_fate.rs:57-63). It does not panic. A node that can lie can already produce the same display, for example by answering a head equal to the block or by leaving out the receipt, so the overflow gives it nothing new. There is no memory effect and no loss of funds, and a later honest answer corrects the status. It is a robustness note worth fixing with a saturating add.

## Routes tried

1. Checked that the values can be supplied: yes, the parser allows up to sixteen hex digits with checked arithmetic and no sanity bound on the head was found.
2. Checked whether it panics: not in the shipped build, because overflow checks are off; the result is an in-block status.
3. Compared with what a lying node can already do: the same display is reachable within range.
4. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
