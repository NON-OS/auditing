# NKA-CLOSED-2026-215: CCID driver wait for a reader asking for more time can block the driver for about 195 seconds

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | smart card reader driver capsule (userland/capsule_driver_ccid) |
| Location | kernel:userland/capsule_driver_ccid/src/ccid/exchange.rs:30-64 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A reader that keeps answering a command with a request for more time restarts a 3 second wait up to 64 times, and the driver loop is single threaded, so one command could block the driver for roughly three minutes.

## Why it is not a finding

The observation is true at the commit: the extension counter allows 64 restarts of a 3 second wait (exchange.rs:52-64). It has no security effect because at this commit nobody can issue a command: the driver's endpoint is held to the empty list (kernel:src/services/registry/held_table.rs:43 and kernel:src/services/registry/held_lists.rs:28), so no capsule is admitted and the kernel sends it nothing. The function that runs exchanges is reached only from request handling and open or close of a holder, all of which need a sender. Capping the total time per command before any client is named for this driver would be a worthwhile robustness change.

## Routes tried

1. Checked who may send to the driver: the held list is empty, so no capsule is admitted.
2. Searched the kernel for any caller of this driver: only the spawn.
3. Checked whether the driver can start an exchange by itself: only the request and session paths call the function that exchanges.
4. Checked the bound: answers for another slot or sequence do not extend the wait, so the arithmetic in the claim holds but the extra waits need a command first.

## Evidence

Checked independently of the original write-up: yes.

- Check was code reading at the commit by a separate reader; every cited line was re-read in a read-only detached checkout.
- Nothing was built or run, no boot, no emulator, no test.
