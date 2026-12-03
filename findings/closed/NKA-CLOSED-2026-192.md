# NKA-CLOSED-2026-192: The ticket lock guard is Sync for any Send payload, but no instantiation has a non-Sync payload

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | kernel SMP ticket lock |
| Location | kernel:src/smp/ticket.rs:38-41; kernel:src/smp/ticket_guard.rs:24-26 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

TicketGuard holds a reference to the lock and so is Sync whenever the payload is Send, even if the payload is not Sync, which is weaker than standard mutex guards.

## Why it is not a finding

Informational. The observation is true at the commit: TicketMutex is declared Sync for T: Send (kernel:src/smp/ticket.rs:38-41) and TicketGuard holds only a reference to it (kernel:src/smp/ticket_guard.rs:24-26), so the guard is Sync under the same bound; the refuter compiled a copy of both definitions to confirm this. But the two instantiations in the kernel use a unit payload (kernel:src/process/foreign/peer_lock.rs:26) and the paging manager, whose fields are plain integers, options and maps with no Cell or raw pointer. Both are themselves Sync, so no unsound sharing exists and nothing is gained. Adding an explicit Sync bound on the guard is a soundness hygiene fix.

## Routes tried

1. Read both definitions and derived the auto trait result.
2. Compiled a field for field replica outside the kernel crate and confirmed the guard of a Cell is Sync; it was not run against the kernel crate.
3. Listed every instantiation and checked the payload types for non-Sync fields and found none.
4. Noted it is the same class as a published latent soundness finding but a different type, so not a duplicate.

## Evidence

Checked independently of the original write-up: yes.

- Re-read every cited line in a detached checkout of the release commit and compared it with the refuter's reasoning. This was code reading at the commit and nothing was run.
- The refuter's own check was also static reading; no kernel boot, test or fuzzing was done for this closed case.
