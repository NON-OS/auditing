# NKA-CLOSED-2026-237: Package install can place the capsule's own fast route and cache budget setting files

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule package installer (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/install/member/name.rs:29-30; kernel:userland/capsule_linux/src/linux/install/image/route_pick.rs:26-31; kernel:userland/capsule_linux/src/linux/install/image/prune.rs:64-72 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The list of reserved paths a package may not write omits two setting files the install code reads from the same store, so a package can write them.

## Why it is not a finding

The observation is true at the commit: the reserved list has three entries (name.rs:29-30) and the two other setting files are read from the same store the package writes. It has no security effect in any committed build. The fast route is used only when the feature is compiled in (route_pick.rs:26-31), the feature is declared empty and no build line enables it, and a host test asserts that (kernel:userland/capsule_linux_proofs/src/tests/calls/guest_route_tests/by_name.rs:88-97). The cache budget is clamped between 256 MiB and 64 GiB and only drops cache entries (prune.rs:64-72). The writer is a package already authenticated by a signed index, signed database or market pin, which already places programs the guest runs. Adding the two paths to the reserved list is a hardening fix worth making before a build enables the fast route.

## Routes tried

1. Checked that the list is incomplete: yes.
2. Checked that the writer and reader use the same store: yes.
3. Checked whether the guest can already write there: no, only installs write the shared tree.
4. Checked the fast route effect: compiled out in every committed build.
5. Checked the cache budget effect: bounded availability change.
6. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
