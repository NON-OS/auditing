# NKA-CLOSED-2026-085: The model fetch tool's argument list is joined with a NUL byte, but its tier string always comes from a compile time table

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_linux model fetch tool (install/fetch) |
| Location | kernel:userland/capsule_linux/src/linux/install/fetch/run.rs:30-37; kernel:userland/capsule_linux/src/linux/install/fetch/fetcher.rs:40-44 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The tier string is appended after a NUL to the verb and passed to the tool runner as one argument blob, so a tier containing a NUL would add extra arguments such as a direct download flag.

## Why it is not a finding

The join is as described (kernel:userland/capsule_linux/src/linux/install/fetch/run.rs:31-36), but no attacker text reaches it. Both callers of the fetcher pass App::tier() of a static App found by exact name in the compile time tier tables (kernel:userland/capsule_linux/src/linux/install/tier/fetch.rs:48; kernel:userland/capsule_linux/src/linux/install/remove/tier.rs:29; kernel:userland/capsule_linux/src/linux/install/apps.rs:104-113). A name that is not an exact table entry is mapped to an unknown tier and never reaches the fetcher (apps.rs:66-76). The tier is a slice of a string literal given to the tier! macro (apps.rs:80-99), and a search of the apps files for a NUL escape found none. Residual design note: the argument encoding has no escaping, so a future caller with runtime text would need its own check.

## Routes tried

1. Read the join in run.rs and confirmed that a NUL in the tier would split the arguments, as claimed.
2. Found every caller of fetcher fetch and remove: two, both passing App::tier().
3. Traced where the App comes from: apps::app returns a static App only for an exact name match, and any other name beginning with the tier prefix is refused as an unknown tier.
4. Searched the tier tables for a NUL escape in any name: none.
5. Duplicate check against the published list: no match.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
