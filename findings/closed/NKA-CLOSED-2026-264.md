# NKA-CLOSED-2026-264: The runtime's exit-hook runner holds its list lock while a hook runs, which can only hang a capsule that registers a hook from inside a hook

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_runtime (exit hooks) |
| Location | kernel:userland/nonos_runtime/src/hooks/run_cleanup.rs:19-24; kernel:userland/nonos_runtime/src/hooks/register.rs:19-21; kernel:userland/nonos_runtime/src/hooks/state.rs:20 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the cleanup runner takes the hook list lock once and calls each hook with the lock held, so a hook that registers another hook would spin forever and the capsule would never exit.

## Why it is not a finding

The observation is true at the commit: run_cleanup locks the list and calls each hook while holding the guard (kernel:userland/nonos_runtime/src/hooks/run_cleanup.rs:19-24), and the spin mutex is not re-entrant. It has no security effect because only the capsule's own code can add a hook, through a function taking a compiled-in function pointer (kernel:userland/nonos_runtime/src/hooks/register.rs:19-21). No other process, call or input adds one, and no capsule in the tree registers any hook at this commit. The only result would be a self-inflicted hang of that capsule at exit. It is a liveness note worth fixing by taking the list out under the lock, releasing it and then running the hooks.

## Routes tried

1. Searched for callers of the registration function across userland: only the definition and re-exports exist, so no trigger today.
2. Checked for outside input that could add a hook: none, hooks are compile-time function pointers.
3. Checked a second thread of the same capsule registering a hook during cleanup: it waits until the loop ends and the process then exits, with no deadlock unless the hook waits for it.
4. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
