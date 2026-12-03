# NKA-CLOSED-2026-094: The virtual file system's guarded-tree gate allows payloads it cannot parse, but every handler refuses the same input

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | virtual file system guarded-tree gate |
| Location | kernel:userland/capsule_vfs/src/server/handlers/util.rs:68-77 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the gate protecting the Linux home and private trees allows a request whose payload is under 4 bytes or whose path it cannot parse, so a handler that parses the path differently could act on a guarded path.

## Why it is not a finding

The gate does allow those inputs (kernel:userland/capsule_vfs/src/server/fs_gate.rs:58; kernel:userland/capsule_vfs/src/server/fs_gate/reach.rs:38-42), but no handler acts on them. The gate runs before every handler from one place (kernel:userland/capsule_vfs/src/server/dispatch.rs:30-32). Every handler starts with a split that refuses a payload under 4 bytes and a payload process id that is not the kernel-stamped sender (kernel:userland/capsule_vfs/src/server/handlers/util.rs:53-61,68-77). The handlers read the same length-prefixed layout as the gate (kernel:userland/capsule_vfs/src/server/fs_gate/paths.rs:32-50), refuse non-UTF-8 paths, and refuse a path that fails the same normalize call (kernel:userland/capsule_vfs/src/server/handlers/path/normalize.rs:29-32).

## Routes tried

1. Sent a short payload: each path-taking handler returns an invalid-argument error from the split.
2. Sent a non-UTF-8 path: each path-taking handler refuses it.
3. Sent a path with a parent component, which the gate cannot normalize: each handler refuses it through the same normalize.
4. Looked at the one handler that uses the raw prefix, the listing handler (kernel:userland/capsule_vfs/src/server/handlers/list.rs:42-51; kernel:userland/capsule_vfs/src/store/fdtable/query.rs:53-70): a raw prefix such as the guarded root followed by a parent component passes the gate and is not stripped, but stored names are normalized and home roots are the guarded root followed by 32 hex digits (kernel:userland/capsule_linux/src/linux/file/private/home.rs:40-44), and private names are filtered to their owner (kernel:userland/capsule_vfs/src/store/fdtable/query.rs:56). The result is empty.
5. Looked at handle operations, which name no path: the handle lookup requires the handle's owner to be the caller (kernel:userland/capsule_vfs/src/store/fdtable/lookup.rs:24-46), so another process cannot use a handle opened on a guarded file.
6. Search not being gated, the directory size count and the usage totals are covered by findings already published or recorded elsewhere, and were not counted here.
7. Not run: the host proofs for the gate.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- The fail-open default of the gate is a fragile design; refusing on an unparsable layout and having the listing use the normalized prefix would remove the reliance on handler agreement.
