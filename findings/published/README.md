# Published findings

Every finding of this audit is published here when it is confirmed, with its evidence, and updated when the maintainers fix it, accept the risk or dispute it. [docs/disclosure.md](../../docs/disclosure.md) has the rules.

73 published: 73 open.
By severity: 1 high, 8 medium, 21 low, 43 informational.

| ID | Title | Severity | Status | Published |
|---|---|---|---|---|
| [NKA-2026-079](NKA-2026-079.md) | The context switch holds a counted reference to the task it enters across a jump that never returns, so no task that has run is ever freed: every thread that ran and ended costs about 12 kB of kernel heap for good, and a capsule holding only IPC can walk the heap to its floor | medium | open | 2026-12-03 |
| [NKA-2026-078](NKA-2026-078.md) | The paging manager keeps one mapping-record map for the whole machine keyed by virtual address; MkMunmap deletes the record before looking at the caller's tables, so any capsule with Memory can make other capsules' MkMunmap a silent no-op | low | open | 2026-12-03 |
| [NKA-2026-077](NKA-2026-077.md) | A capsule with only IPC and Memory can make the power-off wipe skip all process memory: the wipe tries the paging lock once, zeroes kernel stacks still in use, and the machine then hangs or powers off with process memory in RAM | medium | open | 2026-12-03 |
| [NKA-2026-076](NKA-2026-076.md) | vfs OP_USAGE reports store-wide file count and bytes including the guarded /linux-home and /linux-private trees to any FileSystem holder | informational | open | 2026-12-03 |
| [NKA-2026-072](NKA-2026-072.md) | Vendored QuickJS-ng (nonos_qjs) is an unpinned mid-development snapshot that still contains upstream use-after-free bugs; the browser capsule runs page scripts through it | low | open | 2026-12-03 |
| [NKA-2026-068](NKA-2026-068.md) | Loader prints Measured Boot: ACTIVE after one probe extend; a TPM with only a SHA-1 bank gives ACTIVE with no event log | informational | open | 2026-12-03 |
| [NKA-2026-067](NKA-2026-067.md) | Vendored minimp3 equals upstream ca7c706 with no provenance file and lacks two later upstream security fixes | informational | open | 2026-12-03 |
| [NKA-2026-065](NKA-2026-065.md) | getrandom 0.2.17 NONOS backend ignores the CRND result and returns Ok on failure (not compiled by any lockfile in the tree) | informational | open | 2026-12-03 |
| [NKA-2026-063](NKA-2026-063.md) | Capability delegation, multisig, resource-token and chain verifiers have no caller; internals documentation describes them as live | informational | open | 2026-12-03 |
| [NKA-2026-060](NKA-2026-060.md) | nonos-boot-measure tests do not pin the TCG log bank-count and digest-size bounds or the BootError code offsets (mutation gap) | informational | open | 2026-12-03 |
| [NKA-2026-048](NKA-2026-048.md) | Hardened boot check treats a Platform Key larger than 2048 bytes as missing, and the 'verified' flag only means 'read and non-zero' | informational | open | 2026-12-03 |
| [NKA-2026-047](NKA-2026-047.md) | The 64-entry exit-status log evicts the lowest pid, so a child's exit status can be lost after any 64 later exits | informational | open | 2026-12-03 |
| [NKA-2026-045](NKA-2026-045.md) | A fault inside the panic path's CPU-stop step re-runs that step forever; the wipe and power-off are never reached | low | open | 2026-12-03 |
| [NKA-2026-044](NKA-2026-044.md) | Logging documentation disagrees with the code: a 1024-entry RAM log fills on every build and the serial tail is never wiped | informational | open | 2026-12-03 |
| [NKA-2026-042](NKA-2026-042.md) | Overlapping PT_LOAD segments make the ELF loader orphan the replaced physical frames for good | low | open | 2026-12-03 |
| [NKA-2026-041](NKA-2026-041.md) | Pages that do not come from the broker but lie in its two device windows are never scrubbed or freed at exit | medium | open | 2026-12-03 |
| [NKA-2026-040](NKA-2026-040.md) | PCI assign code clears latched status bits, enables decode on unassigned BARs, and a DMA validator is dead code | informational | open | 2026-12-03 |
| [NKA-2026-037](NKA-2026-037.md) | Headline verification pages say more than the proofs, and the counts disagree between documents | informational | open | 2026-12-03 |
| [NKA-2026-036](NKA-2026-036.md) | Crypto.lean and Authorization.lean theorems restate their own definitions; Authorization is listed as refined at level 1 | informational | open | 2026-12-03 |
| [NKA-2026-035](NKA-2026-035.md) | Thirty Kani harnesses, including all crypto constant-time ones, run in no CI job; STATUS.md says there is no CI gate | informational | open | 2026-12-03 |
| [NKA-2026-034](NKA-2026-034.md) | Proof counts come from name matching: 1,174 'proven' and 533 'substantive' mean a theorem names the function | informational | open | 2026-12-03 |
| [NKA-2026-033](NKA-2026-033.md) | Stale comment in smp/cpu_id.rs: six of seven listed vectors do have swapgs trampolines | informational | open | 2026-12-03 |
| [NKA-2026-032](NKA-2026-032.md) | Kernel-stack guard page exists but the project's security pages say it does not | informational | open | 2026-12-03 |
| [NKA-2026-029](NKA-2026-029.md) | Rfc6979 Lean theorems hold for any function and say nothing about nonce distinctness | informational | open | 2026-12-03 |
| [NKA-2026-028](NKA-2026-028.md) | Capsule revocation exists only as lists baked into the kernel image; committed lists are empty and all certs share serial 1 | informational | open | 2026-12-03 |
| [NKA-2026-027](NKA-2026-027.md) | MkCapsuleVerify is a hand-synced copy of the spawn gate and has drifted | informational | open | 2026-12-03 |
| [NKA-2026-025](NKA-2026-025.md) | Demand paging backs any unmapped user page, including the guard pages mmap_va promises | informational | open | 2026-12-03 |
| [NKA-2026-024](NKA-2026-024.md) | STARK enrolment and local-sign limit cover required capabilities only; optional capabilities rest on the manifest signature, while the website and one doc sentence say the proof covers what the capsule holds | informational | open | 2026-12-03 |
| [NKA-2026-022](NKA-2026-022.md) | Lock-screen wrong-entry backoff is cleared by restoring an older sealed lock record | low | open | 2026-12-03 |
| [NKA-2026-019](NKA-2026-019.md) | cut-release green gate reads one page of check runs, ignores unfinished runs, and force-moves tags | informational | open | 2026-12-03 |
| [NKA-2026-018](NKA-2026-018.md) | On a CPU without SMEP, SMAP or UMIP the kernel boots to the full desktop and only prints a warning | informational | open | 2026-12-03 |
| [NKA-2026-013](NKA-2026-013.md) | Data-volume sectors have no freshness binding: a stale sector at the same LBA authenticates, and blockfs digests are self-only | low | open | 2026-12-03 |
| [NKA-2026-011](NKA-2026-011.md) | MkThreadSpawn has no per-process or global thread cap; heap is the first limit and its exhaustion halts the machine | medium | open | 2026-12-03 |
| [NKA-2026-010](NKA-2026-010.md) | nsh.front serves one connection at a time with a per-connection 30 s handshake bound and no per-source limit, so one source can hold the login slot | medium | open | 2026-12-03 |
| [NKA-2026-005](NKA-2026-005.md) | MkCapCheck returns any process's capability bits to any valid token, bypassing the ProcStat redaction | informational | open | 2026-12-03 |
| [NKA-2026-004](NKA-2026-004.md) | Vault root and wifi record key use unbound machine-key labels; a Crypto plus FileSystem capsule can open the wallet blob without the keyring | informational | open | 2026-12-03 |
| [NKA-2026-003](NKA-2026-003.md) | nsh role table, its anchor and revocations live in the shared file store; any FileSystem holder can replace them | low | open | 2026-12-03 |
| [NKA-2026-002](NKA-2026-002.md) | Per-page mapping records are never removed on process exit; global map keyed by VA leaks kernel heap | low | open | 2026-12-03 |
| [NKA-2026-001](NKA-2026-001.md) | Capsule load and verify copy up to 80 MiB per call with no free-heap floor; concurrent calls exhaust the kernel heap and other callers get ENOMEM | medium | open | 2026-12-03 |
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
