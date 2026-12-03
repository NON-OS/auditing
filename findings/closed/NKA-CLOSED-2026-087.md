# NKA-CLOSED-2026-087: A catalogue entry with zero mirrors does not reach the mirror picker's modulo, because the catalogue is refused at load

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | model-fetch capsule catalogue and mirror selection |
| Location | kernel:userland/capsule_model_fetch/src/catalogue/admit.rs:40-41 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that a catalogue file entry with zero mirrors would make the model fetcher divide by zero in its mirror picker and panic, because the parser accepts a mirror count of 0.

## Why it is not a finding

The admission step that runs on every catalogue load rejects any file entry with an empty mirror list (kernel:userland/capsule_model_fetch/src/catalogue/admit.rs:40-41), and check() calls it right after parse() (kernel:userland/capsule_model_fetch/src/catalogue/check.rs:39-40). The fetcher therefore never holds a catalogue with a zero-length mirror list, so the divisor at kernel:userland/capsule_model_fetch/src/get/mirrors.rs:51 is at least 1. Reaching the parser at all also needs a catalogue signed with the marketplace operator key (kernel:userland/capsule_model_fetch/src/catalogue/check.rs:30-38).

## Routes tried

1. Followed check() from parse() to admit() and found the refusal of an empty mirror list for every file entry.
2. Looked for another way to build a catalogue or file value: the only constructors are in parse.rs (lines 51 and 55), the only source of a catalogue is catalogue::load() (kernel:userland/capsule_model_fetch/src/main.rs:78), and the module exports only load (kernel:userland/capsule_model_fetch/src/catalogue/mod.rs:30). No path skips admission.
3. Checked the divisor: the mirror index only grows and is reduced modulo the length (kernel:userland/capsule_model_fetch/src/get/mirrors.rs:77; kernel:userland/capsule_model_fetch/src/get/file.rs:81), and the retry code uses a maximum of 1 and the length (kernel:userland/capsule_model_fetch/src/get/retry.rs:102).
4. Checked the published findings and closed cases for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- Did not run the fetcher with a crafted catalogue.
