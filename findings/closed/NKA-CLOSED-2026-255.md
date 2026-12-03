# NKA-CLOSED-2026-255: Terminal http command builds its request from host and path without rejecting CR, LF or space

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Terminal capsule, http builtin |
| Location | kernel:userland/capsule_terminal/src/command/builtin/nox/http/url.rs:32-48 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The http builtin accepts any host and path and writes them into the request line and Host header, so a CR or LF in them could split headers or requests.

## Why it is not a finding

True at the commit: the URL parser checks only that the host is non-empty, at most 253 bytes and valid UTF-8 (url.rs:32-48), the port parser skips non-digits (url.rs:62-74), and the request builder writes both fields unfiltered (kernel:userland/nonos_http/src/request/serialise.rs:28-51). But no CR or LF can reach the argument. Typed keys drop control characters (kernel:userland/app_skeleton/src/input/text/typed.rs:31-46), pasted text keeps one line and drops control characters (kernel:userland/app_skeleton/src/input/text/paste_line.rs:35-71), commands handed by the desktop shell are refused if any byte is below 0x20 (kernel:userland/capsule_terminal/src/term/handed/parse.rs:53-59), and the tokenizer has no escape processing (kernel:userland/nonos_shell/src/parse/split.rs:31-70). The only party who chooses the URL is the person at the terminal, who could simply type a different URL. It is a robustness note: reject host and path characters outside the allowed sets and reject bad ports.

## Routes tried

1. Traced typed input. Control characters are dropped.
2. Traced clipboard paste. Only the first line is kept and control characters are dropped.
3. Traced commands handed by the desktop shell. Bytes below 0x20 are refused.
4. Traced the tokenizer and variable expansion. No path creates a CR or LF from printable input.
5. Considered a chosen URL. An attacker who could choose it could already choose any host and path.
6. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
