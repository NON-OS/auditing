# NKA-CLOSED-2026-188: Panic message redaction leaves the hex digits of an address, but the function is never reached

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel observability |
| Location | kernel:src/security/observability/redact.rs:44-73 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

In production mode the panic redaction replaces 0x with a marker but copies the following hex digits unchanged, so an address would still show.

## Why it is not a finding

Informational. The observation is true at the commit: after the 'x' the code pushes the marker and the hex digits that follow are copied by the push at kernel:src/security/observability/redact.rs:72, and a trailing 0 is dropped. But redact_panic_message has no caller except serial_log_redacted (kernel:src/security/observability/serial.rs:36-43), which nothing calls, and that wrapper returns early in production mode because should_emit_serial is false when production mode is on and output mode is Minimal (kernel:src/security/observability/policy.rs:19-20,77-79). The kernel also has no KASLR according to its release notes. So nothing is disclosed. It is a correctness defect in unused code; skip the hex run after the x and flush a pending 0.

## Routes tried

1. Read lines 58-72 and confirmed the digits are copied; the refuter ported the logic to Python as a check on the reading, not the Rust.
2. Searched for callers of redact_panic_message and serial_log_redacted and found only re-exports.
3. Checked the gating: production mode starts on, output mode starts Minimal, and nothing else sets either.
4. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
