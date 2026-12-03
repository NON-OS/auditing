# NKA-CLOSED-2026-233: Linux capsule release profile has no overflow checks, so guest controlled arithmetic wraps silently

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule build profile (capsule_linux) |
| Location | kernel:userland/capsule_linux/Cargo.toml:69-77; kernel:userland/capsule_linux/src/linux/file/owner/times.rs:43-48; kernel:userland/capsule_linux/src/linux/file/memfd_seal_maps.rs:36 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The Linux capsule builds with its own release profile that lacks overflow checks, unlike the root manifest which turns them on, so arithmetic on guest supplied values can wrap silently. The candidate named four sites.

## Why it is not a finding

The observation is true at the commit: the capsule is built from its own manifest with a release profile that sets only abort on panic, optimization level and similar (Cargo.toml:69-77), and the root manifest has no workspace table, so its overflow check setting does not reach it. None of the four named sites has a security effect. The time stamp sites only produce a different stored time for the guest's own file or a failed read, and the guest could already choose any value below the wrap point (times.rs:43-48). The address plus 16 site only changes a guest address, and the kernel limits guest reads to the user half. The region sum in memfd_seal_maps.rs:36 cannot wrap, because regions are created through a checked span function bounded by the user half, so the sum stays below 2 to the power 47. Turning on overflow checks for this capsule, or using checked arithmetic, is a hardening fix worth making. Other arithmetic sites in the capsule were not audited here.

## Routes tried

1. Checked whether the root profile applies by workspace inheritance: it does not.
2. Checked the build recipe for a flag override: none found.
3. Traced each of the four sites to its consumer: no effect beyond the guest's own data.
4. Checked the bound on region spans: a checked add and the user half limit.
5. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
