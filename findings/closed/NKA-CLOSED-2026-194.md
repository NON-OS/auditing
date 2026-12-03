# NKA-CLOSED-2026-194: Crypto syscall handlers do not wipe key copies on the stack, but the heap half is wiped on free and the stack needs a second bug

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel crypto syscalls |
| Location | kernel:src/syscall/dispatch/crypto/aead/decrypt.rs:27-41; kernel:src/syscall/dispatch/crypto/primitives/ecdh.rs:15-39; kernel:src/syscall/dispatch/crypto/machine_key.rs:51-55 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The crypto syscall handlers keep caller supplied keys and derived secrets in ordinary locals and vectors and do not clear them, unlike the machine key handler.

## Why it is not a finding

Informational. The stack half is true at the commit: the 32 byte key and nonce arrays and the X25519 values are plain locals that are not wiped (kernel:src/syscall/dispatch/crypto/aead/decrypt.rs:28-35), while machine_key.rs wipes its key (kernel:src/syscall/dispatch/crypto/machine_key.rs:51-55). The heap half is wrong: the global allocator zeroes every freed block when HEAP_ZERO_ON_FREE is set (kernel:src/memory/heap/types/dealloc_impl.rs:67-69), it starts true (kernel:src/memory/heap/manager/globals.rs:25) and nothing clears it. The secrets are the caller's own, and reading leftover stack bytes needs a separate kernel read bug that was not found, so nothing is gained. Wrapping the arrays in a zeroising type is a hygiene fix.

## Routes tried

1. Checked the allocator free path and found it zeroes freed blocks while the flag is on, and found no caller that turns it off.
2. Covered the ciphertext, HKDF, HMAC and capsule request vectors under the same property.
3. Confirmed the stack arrays are not wiped and that the machine key handler wipes at lines 51-55, not 46-50 as the candidate cited.
4. Noted the early return in free for a corrupted block header needs heap corruption first.
5. The crypto capsule side in userland was not read.
6. Checked the published and private lists for a duplicate and found none.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
