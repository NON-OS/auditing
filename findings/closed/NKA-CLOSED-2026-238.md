# NKA-CLOSED-2026-238: Install pin hex parser accepts a leading plus sign in a pair

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Linux compatibility capsule (capsule_linux) |
| Location | kernel:userland/capsule_linux/src/linux/request_install.rs:41-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The parser for the 64 character install pin checks only the length and parses each pair with a routine that accepts a leading plus sign, so non hex spellings are accepted for the same pin.

## Why it is not a finding

The observation is true at the commit: only the length is checked and each pair goes to the integer parser with base 16 (request_install.rs:41-47), which accepts a leading plus sign, so plus f and 0f give the same byte. It has no security effect. Only the 32 pin bytes leave the parser and the text is discarded, later comparisons are on bytes, and cache paths are rebuilt from the bytes in canonical form. Each pair maps to exactly one byte, so no different pin can be reached. Requiring hex digits before parsing, as the cache code does, is a strictness fix worth making.

## Routes tried

1. Checked that the claim is true, with a host check of the standard library behaviour for a leading plus sign.
2. Checked whether the text is used as an identity: no, only the bytes are used.
3. Checked whether a different package could pass: no.
4. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, plus one small check of the Rust standard library parsing behaviour.
- The kernel was not built or run.
