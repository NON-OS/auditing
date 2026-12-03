# NKA-CLOSED-2026-256: Terminal ping with a very long host name indexes past the end of a buffer and panics

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Terminal capsule, ping builtin |
| Location | kernel:userland/capsule_terminal/src/command/builtin/ping/emit.rs:31-69 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

When the host name is about 121 bytes or more, the address formatter in ping writes into an empty slice, which panics and ends the terminal capsule.

## Why it is not a finding

True at the commit, and easier to reach than the candidate thought: a host written with 120 or more leading zeros is accepted as a numeric address without DNS (kernel:userland/capsule_terminal/src/command/builtin/ping/parse.rs:17-46), the 128-byte line is then full (emit.rs:31-39), and the formatter indexes it directly (emit.rs:59-69), so the bounds check fires and the process exits (kernel:userland/libc/src/panic.rs:41-46). The only party that chooses the host is the person typing the command, because typed and pasted text is filtered and handed commands come only from the desktop shell (kernel:userland/capsule_terminal/src/term/handed/parse.rs:53-59). The effect is the user ending their own terminal process, with no memory corruption and no data effect. It is a robustness bug worth fixing: use a checked write in the formatter or size the line to fit.

## Routes tried

1. Asked whether a long host resolves. It does, with no DNS, through leading zeros in a numeric address.
2. Asked who chooses the argument. Only the command line of the person at the terminal.
3. Checked the gates before the emit. They do not limit length.
4. Did not build or run it. Other emit helpers in ping may have the same pattern and were not checked.
5. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
