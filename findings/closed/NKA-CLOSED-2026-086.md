# NKA-CLOSED-2026-086: The login capsule's unlock before its busy check never succeeds for an outside caller, so no key is left unlocked

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_login START_SESSION and capsule_keyring unlock |
| Location | kernel:userland/capsule_login/src/server/handlers/start_session.rs:20-29; kernel:userland/capsule_login/src/state/context/start_session.rs:22-23 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

login unlocks the caller's key in the keyring before it checks whether a session is already open, and does not lock it again on the busy path, so a capsule could leave its own key unlocked while another owner holds the session.

## Why it is not a finding

The order is as described (kernel:userland/capsule_login/src/server/handlers/start_session.rs:20-29), but the unlock never succeeds for an outside caller. login sends the START_SESSION sender's pid as the payload pid (kernel:userland/capsule_login/src/clients/keyring.rs:11-17), and the keyring sees login as the sender and requires the payload pid to equal the sender pid (kernel:userland/capsule_keyring/src/server/caller.rs:22-29; kernel:userland/capsule_keyring/src/server/handlers/unlock.rs:27-31), so it answers EACCES and login returns before the busy check runs. Even if it succeeded the caller would gain nothing: the unlock operation is open to any owner and needs only that the key belongs to the caller (kernel:userland/capsule_keyring/src/store/unlock.rs:20-26), so a capsule can unlock its own key directly without login. Hardening note: if the payload pid mismatch is fixed, move the busy check before the keyring call or lock again on the busy path.

## Routes tried

1. Followed whether the keyring unlock can succeed for a caller other than login: the payload pid and sender pid differ, so it answers EACCES.
2. Checked whether it would matter if it did succeed: any owner can unlock its own keys directly at the keyring, so the session gate adds nothing to bypass.
3. Checked whether the keyring ties lock state to the login session: no such link was found in the keyring code read.
4. Duplicate check: none found.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
