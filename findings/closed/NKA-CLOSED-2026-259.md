# NKA-CLOSED-2026-259: Unchecked u32 subtractions in wallet paint code do not abort the shipped wallet and have no security effect

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_wallet_nonos (paint code) |
| Location | kernel:userland/capsule_wallet_nonos/src/wallet/etna/parts/failure.rs:33; kernel:userland/capsule_wallet_nonos/src/wallet/etna/parts/value.rs:37; kernel:userland/capsule_wallet_nonos/src/wallet/etna/parts/qr.rs:35; kernel:userland/capsule_wallet_nonos/src/wallet/etna/frame_foot.rs:45,54 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that several wallet paint helpers subtract from u32 widths and heights without saturating, so a very small window could panic under overflow checks and end the wallet capsule.

## Why it is not a finding

The subtractions are unchecked as stated (for example kernel:userland/capsule_wallet_nonos/src/wallet/etna/parts/failure.rs:33). The claimed panic does not happen in the shipped build: the wallet is its own package, built with cargo build --release from its own directory (kernel:nonos-mk/capsule.mk:208-210), and its release profile has no overflow checks (kernel:userland/capsule_wallet_nonos/Cargo.toml:48-53). The root profile with overflow checks does not apply to it. So the values wrap, and the paint primitives clip to the surface and to the pixel slice, which means a wrong drawing in a very small window and nothing more. The only party who sets the window size is the local user or the compositor, not a less-trusted capsule, so nothing is gained. It is a robustness note worth fixing: use saturating subtraction as the neighbouring layout code already does, so a development build cannot abort.

## Routes tried

1. Checked which build profile applies to the capsule: its own release profile, without overflow checks, so no panic.
2. Followed the wrapped values into the paint primitives: they return early or clip to the surface and slice, with no out of bounds write and no long loop.
3. Checked what sets the minimum window size: the app skeleton holds a floor, but display room can override it near the display edge. Whether the window manager allows that origin was not traced.
4. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
