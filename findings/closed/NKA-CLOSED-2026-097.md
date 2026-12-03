# NKA-CLOSED-2026-097: The wallet's swap token table gives the NOX token the zero address, but no swap path can be reached at this commit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | wallet capsule swap screen |
| Location | kernel:userland/capsule_wallet_nonos/src/wallet/screen/swap/click.rs:38-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the wallet's swap token table gives the NOX token the all-zero address, which the code treats as the chain's native coin, so a swap paying with NOX would skip the allowance step and be sent in the wrong shape.

## Why it is not a finding

The table does give NOX the zero address and the native test is true for it (kernel:userland/capsule_wallet_nonos/src/wallet/swap/token/list.rs:27,42; kernel:userland/capsule_wallet_nonos/src/wallet/swap/token/kind.rs:33-35), but the only use of that test sits behind a quote that is never ready. The pool in use is the unwired one (kernel:userland/capsule_wallet_nonos/src/wallet/pool/active.rs:23-25), which returns no reserves and no gas (kernel:userland/capsule_wallet_nonos/src/wallet/pool/unwired.rs:26-31), so the quote stays at its default (kernel:userland/capsule_wallet_nonos/src/wallet/event/swap/swap_quote.rs:28-44). The click handler returns an enter-an-amount message whenever the quote is not ready, before the native test (kernel:userland/capsule_wallet_nonos/src/wallet/screen/swap/click.rs:38-46). The swap action is also filtered off the home screen (kernel:userland/capsule_wallet_nonos/src/wallet/screen/home_actions.rs:38-42).

## Routes tried

1. Searched for other uses of the native test: only the click handler.
2. Searched for any transaction built from a token address under the swap, event and screen folders: only the table lookup (kernel:userland/capsule_wallet_nonos/src/wallet/swap/token/lookup.rs:24-26) and the native test. No router call or approve builder for swaps exists, and the only constructor of a ready quote is never reached (kernel:userland/capsule_wallet_nonos/src/wallet/swap/quote/build.rs:27-30).
3. Looked for a way to set the swap step: it is only ever set to 0 (kernel:userland/capsule_wallet_nonos/src/wallet/screen/swap/click.rs:57; kernel:userland/capsule_wallet_nonos/src/wallet/event/swap/swap_pair.rs:66; kernel:userland/capsule_wallet_nonos/src/wallet/state/forget_live.rs:48).
4. Checked the published findings and closed cases for a duplicate: none.
5. This is a latent correctness issue to fix before a pool is wired: give NOX its real contract address and mark native coins explicitly.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
