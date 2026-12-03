# NKA-CLOSED-2026-239: Login session start asks the keyring for the caller's key but the keyring accepts only the sender's own pid

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | login capsule (capsule_login) and keyring capsule (capsule_keyring) |
| Location | kernel:userland/capsule_login/src/server/handlers/start_session.rs:20-20; kernel:userland/capsule_keyring/src/server/caller.rs:22-29; kernel:userland/capsule_keyring/src/server/handlers/unlock.rs:27-31 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Login passes the pid of whoever started a session to the keyring unlock request, but the keyring accepts a payload pid only when it equals the pid of the message sender, which is login. The candidate suspected the session path fails for every other caller.

## Why it is not a finding

The observation is true at the commit: login sends the caller pid as payload (start_session.rs:20) and the keyring returns access denied unless it equals the sender pid, with no special case for login (caller.rs:22-29, unlock.rs:27-31). It has no security effect because it fails closed: the result is a denial, with no leak, privilege or corruption. The store also requires the key owner to match the caller (kernel:userland/capsule_keyring/src/store/unlock.rs:20-26). No capsule in the tree sends the start session operation, so no shipped flow breaks visibly. It is a functional design mismatch worth settling, without loosening the general caller check.

## Routes tried

1. Checked the wire format on both sides: they match, so the request arrives as an unlock.
2. Checked the sender the keyring sees: the kernel attributed pid, login's own.
3. Checked the gates before the handler: no login special case.
4. Checked for any live caller of the start session operation: none outside proof crates.
5. Checked the published findings for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the recorded commit by a separate refuter, who re-read every cited line from a detached read only checkout.
- Nothing was built or run, no boot and no measurement, so the case rests on reading the code.
