# NKA-CLOSED-2026-269: One shell line of many seq commands is stopped at 1 MiB of output by the sink the real shell front uses; the large-memory result came from the fuzz harness sink

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nsh shell session (seq builtin, per-line step and output limits) and its network shell front |
| Location | kernel:userland/nonos_shell/src/builtin/seq.rs:27-62, kernel:userland/nonos_shell/src/session/mod.rs:47, kernel:userland/nonos_shell/src/session/simple.rs:66-91, kernel:userland/nonos_shell/src/out.rs:63-95, kernel:userland/capsule_nsh_front/src/shell.rs:93-94, kernel:userland/capsule_nsh_front/src/line.rs:25,62-66 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-11-29 |
| Closed | 2026-12-03 |

## The claim

A candidate found that the nsh shell's seq builtin is capped per command (100000 rows) but a line may hold up to 100000 commands, so one short line could produce millions of output rows and several hundred megabytes of memory, shown on a host fuzz harness.

## Why it is not a finding

The harness numbers reproduce, but they come from the fuzz harness's output sink, which has no bound. The only product caller of the session's line runner is the network shell front, and it passes a sink that keeps at most 1 MiB for one line, then writes a stop notice and reports itself full. The session checks that flag before every step and refuses the next command once it is set. The front also drops any line longer than 4096 bytes, so the claimed 100000 commands in one line cannot be sent. With the real sink, one line of at most 4 KiB produced at most about 1 MiB of output in a few milliseconds and about 3 MB of memory on the host. The single remaining cost is that one seq command does not check the full flag itself and still loops its 100000 rows after the sink is full, which takes milliseconds.

## Routes tried

1. Reran the candidate's harness input on the existing fuzz binary: one seq command took 0.34 s and 46 MB, seventy seq commands in one line took about 6 s and 713 MB, so the harness half of the claim reproduces. The harness sink keeps every row.
2. Found which sink the product uses: the only caller of the line runner outside the proof crates is the shell front, and it passes a sink capped at 1 MiB (CRLF_MAX). Measured it with a separate host probe built on the same session code: seventy seq commands (769 byte line) gave 1048604 bytes, full flag set, 3 ms, about 3.3 MB of memory, ending with an output-stopped notice.
3. Tried the longest line the front accepts (4091 bytes, 372 seq commands): same 1 MiB stop, 7 ms, about 3.2 MB of memory.
4. Tried pipelines (seq piped to tail, and to sort then tail), 195 and 150 per line: each row a pipe carries is charged as a step, so the session stopped after 100000 steps with a short message, 16 ms and 65 ms.
5. Checked the line length bound: the front drops a line over 4096 bytes, so the candidate's figure of up to 100000 commands and about 10^10 rows per line cannot be reached.
6. Checked the graphical terminal named in the chain: it does not call this session's line runner, it has its own command dispatch, so the candidate's code path is not the terminal's. The terminal's own seq and scrollback bounds were not tested.

## Evidence

Checked independently of the original write-up: yes.

- Ran the candidate's two inputs on the existing host fuzz binary and compared the printed times and memory with the candidate's.
- Built a small host probe over the session code with the real 1 MiB sink and a host that answers nothing, and ran the line shapes listed above.
- Not done: no booted shell session and no network client against an image; the graphical terminal's own bounds were not tested; main was not examined.
