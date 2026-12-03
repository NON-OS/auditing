# NKA-CLOSED-2026-200: A short brightness request with a truncated panel field is read as 'all panels' by the ACPI capsule

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_acpi (backlight service) |
| Location | kernel:userland/capsule_acpi/src/server/brightness.rs:50-62 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

In the set-brightness handler the panel id is read with req.get(2..6). A request of 3 to 5 bytes gives no panel, which the code treats as 'every panel' instead of rejecting a malformed request.

## Why it is not a finding

The observation is true at the commit: brightness.rs:52 gives None for a short request and the set_all call then applies to every output. It has no security effect, because the documented two-byte form (operation and percent) already means every panel, and only the desktop shell service owner may send this operation. A malformed three to five byte request therefore gives that caller exactly what its well-formed request gives. The slice read is checked, so there is no out of range access, and the percent is bounded to 100. It is a parsing leniency worth tightening: treat any length other than 2 or 6 as invalid.

## Routes tried

1. Checked whether a sender other than the desktop shell can reach the operation: no, the policy admits only the owner of that named service.
2. Checked whether the short form reaches anything the two-byte form does not: it does not, both give no panel and take the same path.
3. Checked for an out of range read: the slice access is checked and returns None when short.
4. Checked the published findings and the status board for the same item: no match.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
