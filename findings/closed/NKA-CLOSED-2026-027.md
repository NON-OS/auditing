# NKA-CLOSED-2026-027: Restoring a paused import stream accepts unchecked block addresses, but only the kernel can write the saved state

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | block filesystem import resume (file stream state) |
| Location | kernel:src/fs/blockfs/file_stream/state.rs:50-70; kernel:src/fs/blockfs_volume/import_feed/resume.rs:50; kernel:src/fs/blockfs_volume/import_guard/guard.rs:30-47; kernel:src/fs/blockfs_volume/import_guard/name.rs:35-44 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Restoring a paused import loads the pointer block count and the root and pending block addresses from a saved mark without validating them, so a forged mark could make a finished file point at the blocks of other files.

## Why it is not a finding

The load function checks only length, tail length, block count, size and fill (kernel:src/fs/blockfs/file_stream/state.rs:50-70), but the bytes come only from a mark file the kernel itself wrote from its own live stream. The import feed refuses any name ending in .partial or .sha256 (kernel:src/fs/blockfs_volume/import_guard/name.rs:35-44), and VFS writes to the volume call guard, which refuses those names (kernel:src/fs/blockfs_volume/import_guard/guard.rs:30-47). Raw sectors are sealed with ChaCha20-Poly1305 under the volume key, so a disk attacker without the key cannot forge them.

## Routes tried

1. Named the mark through the import feed call: refused by the kept-name test.
2. Wrote the mark name through the VFS, including trailing slash variants: refused by guard, and rename goes to the RAM file system only.
3. Checked the other writers of the volume for a caller chosen name: none.
4. Forged the mark sectors on the raw disk: the tag check needs the volume key.
5. Checked a mark made for another stream: decode requires the same digest and byte count.
6. Not checked: replay of an older sealed mark by a raw disk attacker, which replays kernel written values and is the general question of sector rollback. Nothing was built or run.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
