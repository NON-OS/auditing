# NKA-CLOSED-2026-202: The audio player's download part file uses a guessable shared temporary path

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_audio_player (download job) |
| Location | kernel:userland/capsule_audio_player/src/app/fetched.rs:198-202; kernel:userland/capsule_audio_player/src/fetch/job.rs:84-91,115-122; kernel:userland/capsule_vfs/src/server/fs_gate.rs:39-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The audio player names a download's part file /tmp/music-<pid>-<id>.part, reopens and resumes it if it has bytes, checks only the first part of the file and renames it into the music folder. Another process that can write /tmp could pre-create or swap that file.

## Why it is not a finding

The mechanics are true at the commit: fetched.rs:200-202 builds the predictable path, job.rs:84-91 reopens and resumes it, and job.rs:115-122 checks the lead and renames it into place. It has no security effect because the only party that can write that file is one holding the FileSystem capability, which the file service enforces (fs_gate.rs:39-46), and such a party can already write any file directly into the music folder or overwrite existing tracks. The race gives it nothing it lacks, except that planted bytes would appear under the name of a download the user asked for. Decoder exposure is the same as for any file copied into the folder and is tracked separately. It is a hardening note worth fixing: create the part file exclusively with a random name and check the whole file.

## Routes tried

1. Looked for a per-capsule /tmp or per-path rights in the file service: none found, but none are needed for the verdict.
2. Checked whether a capsule without the FileSystem capability can reach /tmp: no, the gate refuses it.
3. Checked decoder exposure: the planted file reaches the same decoders as any file placed in the music folder, and decoder bugs are handled in separate items.
4. Checked the published findings and the status board for the same item: no match; the published file service items concern the guarded trees, which is different.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
