# NKA-CLOSED-2026-033: Keyring store request wraps a long key length into a 16-bit field

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel keyring capsule client and protocol |
| Location | kernel:src/security/keyring_capsule/protocol/encode/store.rs:35-36 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

encode_store writes the key length as a 16-bit value but appends all key bytes, so data longer than 65535 bytes would produce a mis-framed request that the keyring capsule might parse as a shorter key or as trailing fields.

## Why it is not a finding

The unchecked 16-bit cast is real, but it fails closed. The receiving handler returns an error unless the frame length equals the header plus the declared data length exactly (kernel:userland/capsule_keyring/src/server/handlers/store.rs:41-44), so a wrapped length never yields a stored short key or a smuggled field. The only kernel caller passes a fixed 32-byte key (kernel:src/fs/blockfs_volume/format_volume.rs:20-26).

## Routes tried

1. Confirmed the cast exists and the client does not check the length (store.rs:35-36 and kernel:src/security/keyring_capsule/client/store.rs:25-30).
2. Searched for callers. The sweep's note that none exists was wrong: format_volume calls store with a 32-byte array. No syscall passes caller-sized data into store.
3. Read the receiver: a length mismatch gives an EINVAL reply, so no trailing bytes are parsed as another field.
4. Checked the transport reply bound (kernel:src/services/lifecycle/transport.rs:97). Request size limits were not traced and were not needed given the receiver check.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: hygiene only. Return an error in encode_store when data.len() exceeds u16::MAX.
