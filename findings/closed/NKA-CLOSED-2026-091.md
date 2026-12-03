# NKA-CLOSED-2026-091: The process manager's name-based service and admin checks have no route for an untrusted capsule to take a reserved name

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | process manager monitor |
| Location | kernel:src/kernel_core/process_spawn/capsule_spawn/from_vfs/load/name_rule.rs:51-72 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the process manager's monitor decides whether a process is the init process or a watched service from its name string alone, so a process carrying such a name would hide an admin holder and suppress a missing-service alert.

## Why it is not a finding

The monitor does compare names (kernel:userland/capsule_process_manager/src/pm/security/monitor.rs:129; kernel:userland/capsule_process_manager/src/pm/security/monitor.rs:80-92), but no route was found for an untrusted party to give a process one of those names. No syscall renames a process: the rename function is called only from a procfs writer that has no caller (kernel:src/process/api.rs:96-97; kernel:src/fs/procfs/pid/comm.rs:28-30). A capsule loaded at run time takes its name from its manifest, and the loader refuses a name under a baked core entry unless the capsule's namespace matches, and limits a publisher capsule to names under its own namespace (kernel:src/kernel_core/process_spawn/capsule_spawn/from_vfs/load/name_rule.rs:51-72).

## Routes tried

1. Looked for a rename after spawn: none, see above.
2. Looked at run-time capsule load (kernel:src/syscall/contract/cap_table/mk_proc.rs:41-44): the process name is the manifest's endpoint name (kernel:src/kernel_core/process_spawn/capsule_spawn/from_vfs/load/spawn.rs:40-59) and passes the name rule above.
3. Looked at foreign guests: they are named with a foreign prefix, never a bare service name (kernel:src/process/foreign/spawn_guest.rs:33-34), and need the foreign-exec capability (kernel:src/syscall/contract/cap_table/mk_device.rs:60-66).
4. Looked at spawning an instance of a baked app: the name comes from the image (kernel:src/syscall/microkernel/spawn_instance.rs:60-74). Threads are named thread (kernel:src/process/core/table/thread_spawn.rs:59).
5. Residue not settled: the name init is not in the baked core list, so it can be declared only by a project-signed capsule or by a publisher whose certified namespace is exactly init; publisher namespace issuance was not traced. A project-signed capsule is trusted code in the threat model. The name-based design is an informational note.
6. Checked the published findings and closed cases for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
