# NKA-CLOSED-2026-184: Developer-root confirmation code can be guessed by re-requesting, with no rate limit (duplicate of NKA-2026-073)

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel developer-root enrolment |
| Location | kernel:src/security/dev_roots/enrol.rs:30-49; kernel:src/security/dev_roots/consent.rs:38-51; kernel:src/security/dev_roots/pending.rs:44-61; kernel:src/syscall/microkernel/enrol_dev_root.rs:36-77 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said that a capsule holding the developer-root enrolment capability can call request and confirm in a loop, with no throttle, and guess the six-digit console code, so the requirement that a person approves on the console does not bind that holder.

## Why it is not a finding

This is the same bug as NKA-2026-073. Each request arms a fresh random code (kernel:src/security/dev_roots/consent.rs:38-51), any answer clears the pending slot (kernel:src/security/dev_roots/pending.rs:47-61), and neither request_dev_root (kernel:src/security/dev_roots/enrol.rs:30-49) nor the syscall layer (kernel:src/syscall/microkernel/enrol_dev_root.rs:36-77) counts failures or delays the next request. The attacker must hold the enrolment capability, which in-tree only the setup wizard receives (kernel:src/userspace/capsule_setup_wizard/spawn.rs:57), and the syscall gate checks it (kernel:src/syscall/contract/cap_table/mk_proc.rs:30-34). It is already rated low in NKA-2026-073.

## Routes tried

1. Looked for a throttle in the syscall layer; sys_dev_root_request and sys_dev_root_confirm have no counter, delay or lockout.
2. Looked for limits in request_dev_root; it checks the capability, registry state, a non-zero root and table space, and none limits retries.
3. Checked that each request allows one guess and re-arming draws a new code, so each pair is an independent one in a million try.
4. Checked who holds the capability in-tree; only the setup wizard.
5. Compared with published findings by content and matched NKA-2026-073 on the same files.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
