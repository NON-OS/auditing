# NKA-CLOSED-2026-214: CDC ACM serial driver close does not cancel a break held with 0xFFFF

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | USB serial driver capsule (userland/capsule_driver_cdc_acm) |
| Location | kernel:userland/capsule_driver_cdc_acm/src/session.rs:28-49 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The break operation accepts any 16 bit duration, and a value of 0xFFFF holds the break until a break of 0 is sent. Close and open do not send a break of 0, so the next holder of the serial line would inherit a held break.

## Why it is not a finding

The observation is true at the commit: close only drops DTR and RTS, clears the receive buffer and releases the owner, and open resets state and raises DTR and RTS without a break of 0 (session.rs:28-49). It has no cross-party effect because the kernel holds this driver's endpoint to the terminal app only (kernel:src/services/registry/held_table.rs:53, enforced by the endpoint gate in kernel:src/services/registry/held_gate.rs:31-40), so the next holder is the same principal. The only result is a line state left behind for the user's own serial line. Sending a break of 0 in close and open would be a worthwhile robustness fix.

## Routes tried

1. Checked whether an arbitrary capsule can open the endpoint: no, it is held to the terminal app by name, port and pid checks.
2. Checked whether another principal can become the terminal app: the name is a system name tied to a registered pid, so no route was found.
3. Device behaviour of 0xFFFF was not testable by reading and does not matter once the first route holds.
4. Checked a holder reaped without close: it leaves the same state and the same principal.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
