# NKA-CLOSED-2026-115: aarch64 memory tagging is set up so only tag 0 can be generated, and tag checking is never enabled

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 security, memory tagging |
| Location | kernel:src/arch/aarch64/security/mte/init.rs:46-51; kernel:src/arch/aarch64/security/mte/tag.rs:19-25; kernel:src/arch/aarch64/security/mte/control.rs:23-33 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

GCR_EL1 is written with exclude mask that leaves only tag 0 allowed, and no code ever turns on tag-check faults, so the memory tagging hardening has no effect.

## Why it is not a finding

The observation is true at the commit: kernel:src/arch/aarch64/security/mte/init.rs:47 writes 0xFFFF shifted left by one, which excludes tags 1 to 15, and no code outside the module calls the mode-setting or tag functions, so tag checking is never on. It has no security effect because it is kernel boot configuration with no attacker input, and no other code relies on the protection. The cost is only that a hardening feature gives no benefit, and the documentation line kernel:docs/architectures/aarch64.md:75 says memory tagging is turned on, which overstates it. It is a hardening and documentation note worth fixing: exclude only tag 0, enable a checking mode, or correct the text.

## Routes tried

1. Confirmed the register bit layout against the constant: only tag 0 is allowed.
2. Searched for callers of the mode-setting and tag functions outside the module: none.
3. Considered the top-byte-ignore setting for user pointers: the usercopy bound rejects pointers above the user range.
4. Noticed an inconsistent feature gate between init and the mode setter, which has no caller.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
