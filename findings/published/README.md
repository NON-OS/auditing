# Published findings

Every finding of this audit is published here when it is confirmed, with its evidence, and updated when the maintainers fix it, accept the risk or dispute it. [docs/disclosure.md](../../docs/disclosure.md) has the rules.

34 published: 34 open.
By severity: 1 high, 2 medium, 13 low, 18 informational.

| ID | Title | Severity | Status | Published |
|---|---|---|---|---|
| [NKA-2026-075](NKA-2026-075.md) | Kernel RSA-OAEP decrypt returns the wrong plaintext for every message and does not check the padding, despite a comment claiming constant-time Manger protection (no caller) | informational | open | 2026-12-01 |
| [NKA-2026-074](NKA-2026-074.md) | Kernel RSA-PSS verify tests bit 0 instead of bit 7 of the encoded message: about half of all valid signatures are rejected and an invalid one is accepted (no caller) | informational | open | 2026-12-01 |
| [NKA-2026-073](NKA-2026-073.md) | Developer-root enrolment confirmation code is six digits and the request that arms it has no rate limit, so its only holder can enrol a root of its own choice without a person | low | open | 2026-12-01 |
| [NKA-2026-071](NKA-2026-071.md) | A Network holder that polls net.nym before its first directory fetch starves the fetch and the gateway connect, so the shipped socks5 client is refused | informational | open | 2026-12-01 |
| [NKA-2026-070](NKA-2026-070.md) | A surface owner that unmaps an attached surface in two calls loses all its frames for good: the Keep rule never records them for a later free | low | open | 2026-12-01 |
| [NKA-2026-069](NKA-2026-069.md) | Two threads of one capsule calling MkMmap at the same fixed address both succeed; the first call's frames are orphaned for good, also after the capsule ends | medium | open | 2026-12-01 |
| [NKA-2026-066](NKA-2026-066.md) | The static release-guard script fails at the release commit and release.yml does not run it | informational | open | 2026-12-01 |
| [NKA-2026-062](NKA-2026-062.md) | Bootloader NvIndex::is_platform, is_owner and is_endorsement can never return true | informational | open | 2026-12-01 |
| [NKA-2026-055](NKA-2026-055.md) | The bootloader's formal proof of its TPM rollback-floor response handling checks the response for well-formedness but never asserts that a successful response code is actually required | informational | open | 2026-11-24 |
| [NKA-2026-054](NKA-2026-054.md) | The bootloader's own dependency lockfile carries nine unsound-crate advisories and one yanked crate that the project's supply-chain gate never checks | informational | open | 2026-11-24 |
| [NKA-2026-053](NKA-2026-053.md) | The repository's own static release-checks script fails at the release commit, and no CI workflow runs it | informational | open | 2026-11-24 |
| [NKA-2026-052](NKA-2026-052.md) | The demand-paging budget is charged per thread rather than per capsule, so a capsule with multiple threads can demand-fill memory well past the stated limit without ever holding the Memory capability | low | open | 2026-11-24 |
| [NKA-2026-051](NKA-2026-051.md) | MkCapsuleLoad copies up to five attacker-sized buffers into kernel memory before any check, and on one CPU this can hold the machine's only core for close to a second | low | open | 2026-11-24 |
| [NKA-2026-050](NKA-2026-050.md) | capsule_browser's HTML tree builder pops the open-element stack empty when the parser's depth cap evicts a table cell, and a later tag underflows and panics | low | open | 2026-11-24 |
| [NKA-2026-030](NKA-2026-030.md) | With no IOMMU unit in service, standard and server images let a claimed PCI device DMA to all RAM | informational | open | 2026-11-23 |
| [NKA-2026-009](NKA-2026-009.md) | MkKill and MkExit end one task only: sibling threads of a killed capsule keep running with its capabilities and its parent cannot kill them | low | open | 2026-11-23 |
| [NKA-2026-008](NKA-2026-008.md) | IPC TOTAL_BYTES_MAX (96 MiB) is not tied to free heap and one capsule can fill it using its own threads, refusing all IPC system-wide | medium | open | 2026-11-23 |
| [NKA-2026-007](NKA-2026-007.md) | IPC inbox count limit has no sender term: one sender can fill all 1024 slots of any inbox it may message, contradicting the documented half-inbox bound | low | open | 2026-11-23 |
| [NKA-2026-049](NKA-2026-049.md) | vfs OP_DIRSTAT on an ancestor directory counts the guarded /linux-home and /linux-private trees for a caller without ForeignExec | low | open | 2026-11-22 |
| [NKA-2026-046](NKA-2026-046.md) | stark-attest aggregate verifier: a header depth of 65 or more makes a shift overflow and panics in overflow-checked builds | informational | open | 2026-11-21 |
| [NKA-2026-043](NKA-2026-043.md) | JPEG DHT with a 255-entry length class aborts the image codec capsule (u8 loop counter overflow) | low | open | 2026-11-20 |
| [NKA-2026-039](NKA-2026-039.md) | Counts and release state disagree across README, release notes, EVIDENCE.json and security pages | informational | open | 2026-11-20 |
| [NKA-2026-038](NKA-2026-038.md) | sys::sync::SeqLock is a data race as written (Miri reports it); no caller | informational | open | 2026-11-20 |
| [NKA-2026-031](NKA-2026-031.md) | Syscall-return signal hook captures rbx and r12-r15 from live registers three Rust frames deep (latent) | informational | open | 2026-11-19 |
| [NKA-2026-026](NKA-2026-026.md) | nonos-dev-attest is accepted beside nonos-production although three comments say it is refused | informational | open | 2026-11-19 |
| [NKA-2026-023](NKA-2026-023.md) | Committed image capability ceiling disagrees with the capsule catalogue; the project's own check fails at the tag | informational | open | 2026-11-18 |
| [NKA-2026-021](NKA-2026-021.md) | PIE ELF with e_entry near 2^64 panics the kernel after mapping; RELRO page walk is unbounded under the global loader lock | low | open | 2026-11-18 |
| [NKA-2026-020](NKA-2026-020.md) | ELF loader RELATIVE relocation stores 8 bytes through one frame; an unaligned r_offset writes into the physically next frame | high | open | 2026-11-18 |
| [NKA-2026-017](NKA-2026-017.md) | PQClean tamper gate (check-pqclean-pin.sh) fails at the release commit and no CI step runs it | informational | open | 2026-11-18 |
| [NKA-2026-016](NKA-2026-016.md) | STARK chained query grind: a fresh query draw costs 2^(g-3), not 2^g, so published soundness figures are overstated by about 2 to 3 bits | informational | open | 2026-11-18 |
| [NKA-2026-015](NKA-2026-015.md) | vfs OP_SEARCH truncates to max_hits before removing guarded hits, giving any FileSystem holder a content oracle for /linux-home and /linux-private | low | open | 2026-11-18 |
| [NKA-2026-014](NKA-2026-014.md) | proof-corpus-root.sh axiom allowlist is vacuous: the corpus root forms with an added axiom | low | open | 2026-11-18 |
| [NKA-2026-012](NKA-2026-012.md) | Measured boot verdict takes the last PCR 4 application as the loader that ran, so an enrolled loader loaded and never started is admitted as MEASURED | informational | open | 2026-11-18 |
| [NKA-2026-006](NKA-2026-006.md) | Rollback floor counter and base are held with empty authorisation, so a local TPM user can raise it, reset it or squat the base | low | open | 2026-11-17 |
