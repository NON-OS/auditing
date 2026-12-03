# NKA-CLOSED-2026-035: About screen trusts whichever process answers the attest service name

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | About capsule proofs screen and service registry |
| Location | kernel:userland/capsule_about/src/about/data/proofs/read/board.rs:29-55 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The About capsule looks up the attest service by name and shows its route board as anonymity evidence without checking the answering process. A process that held the name before the real service could present a false Attested, and anonymous verdict.

## Why it is not a finding

No capsule can own the name attest except the kernel-spawned attest capsule. Runtime registration is refused for any name outside five net.* names (kernel:src/syscall/microkernel/ipc/register_allowed.rs:25-44, kernel:src/services/registry/reserved.rs:31-36). The registry refuses a name or port already held (kernel:src/services/registry.rs:66-68). A loaded publisher capsule that declares a system name is refused at spawn (kernel:src/kernel_core/process_spawn/capsule_spawn/runner/publisher_gate.rs:31-35), and attest is on the system name list (kernel:src/services/registry/system_names.txt:65).

## Routes tried

1. Traced who registers attest: the kernel spawns it from the embedded verified image on port 4444 (kernel:src/userspace/capsule_attest/spawn.rs:29-55) as part of the desktop spawn plan.
2. Tried runtime registration through MkServiceRegister: EPERM for any capsule. The self re-register branch needs the caller to already own the name and port.
3. Tried registry replacement: first holder wins, no replace.
4. Tried a publisher capsule declaring attest in its manifest: refused by publisher_gate, including while the supervisor restarts attest.
5. Checked the lookup then call by port in board.rs: ports are unique in the registry, and 4444 belongs to the attest spec.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: informational. About trusts the registry alone and does not read the answering pid (board.rs:29-34 passes a null pid pointer). Fix direction is to check the answering pid against the kernel-spawned attest pid.
