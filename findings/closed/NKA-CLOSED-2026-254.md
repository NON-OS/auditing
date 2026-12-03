# NKA-CLOSED-2026-254: Terminal builtins print untrusted text to the terminal emulator without filtering control characters

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Terminal capsule, output path |
| Location | kernel:userland/capsule_terminal/src/command/output/writeln.rs:20-22 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Builtins such as git log, ls, tail and the market listing write bytes from elsewhere straight to the terminal emulator, so escape sequences in them are interpreted and could spoof the display or reach input.

## Why it is not a finding

True at the commit: the output path goes from writeln through push_line, push_raw and feed_raw to the emulator with no filter (kernel:userland/capsule_terminal/src/term/scrollback/push_line.rs:23-29, kernel:userland/capsule_terminal/src/term/scrollback/feed_raw.rs:21-36), and the git log builtin writes author and message bytes as they are (kernel:userland/capsule_terminal/src/command/builtin/git/log.rs:44-53). The effect found is screen spoofing inside the terminal's own window. No route to input injection exists. Every emulator reply is fixed-format or numeric, or hex-encoded for the capability query (kernel:userland/nonos_vt/src/term/answer/report.rs:25-64, answer/tcap.rs:32-56), replies go only to the stdin of a running external program (kernel:userland/capsule_terminal/src/jobs/external.rs:49-54) and never to the line editor, the clipboard request is parsed but never taken by the terminal, and links are stored but nothing acts on them. It is a hardening note: replace control and C1 characters in text the builtin did not write.

## Routes tried

1. Read every reply generator in the emulator. None carries raw attacker bytes.
2. Followed where replies go. Only to a running external job, as a tty would.
3. Checked the clipboard request and hyperlink paths. Parsed or stored but never acted on by the terminal.
4. Checked for a window-title path into another component. None found.
5. Did not check the emulator parser for memory errors or hangs on hostile sequences, which belongs to another review.
6. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
