# NKA-CLOSED-2026-104: The bootloader firmware validation hash is not SHA-256, but nothing calls it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | bootloader firmware validation (nonos-bootloader/src/firmware/validation) |
| Location | kernel:nonos-bootloader/src/firmware/validation/checksum.rs:58-126 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

calculate_sha256 processes the last partial block zero filled with no 0x80 terminator and no length, so its output is not SHA-256 and a blob padded with trailing zero bytes keeps its digest.

## Why it is not a finding

True and without a security effect at this commit. The function builds each 64 byte chunk with missing words set to 0 and never adds the terminator or the bit length (kernel:nonos-bootloader/src/firmware/validation/checksum.rs:64-76,104-112), so its output is not SHA-256 for any input and data followed by zero bytes inside the last block gives the same digest. verify_checksum and validate_firmware_integrity use it (checksum.rs:121-123), but a search of the bootloader and kernel finds only the definitions and their re-exports, and no call site. The live firmware package path states that the loader checks nothing and that each driver holds its files' hashes, and does not use this module. With no caller, no party reaches the weak check. If a later change verifies firmware with it, it should be replaced first.

## Routes tried

1. Read the hash loop and confirmed no padding and no length block, so the claim about the function holds.
2. Searched for callers of calculate_sha256, verify_checksum, validate_firmware_integrity and calculate_crc32 over the whole tree: only definitions and re-exports.
3. Checked other firmware checksum users: the cache compares its own 32 bit checksum, and the registry only stores a checksum field without verifying it with this function.
4. Checked the live firmware package path: it does not use this module.
5. Duplicate check: no match.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a clean checkout at the audited commit and compared it with the claim and the original reasoning.
- Nothing was built or run: this check was code reading only, and no test or boot was used.
