# NKA-CLOSED-2026-113: The aarch64 device tree blob is covered by a bounds check that spans only one byte

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 boot, device tree adapter |
| Location | kernel:src/arch/aarch64/boot/dtb_adapter/parse.rs:43-52; kernel:src/arch/aarch64/mmu/pointer.rs:48-62 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

populate() converts the device tree address with ram::<u8>, which checks a single byte, and then builds a slice of up to 2 MiB from it, although the comment above the call says the call reaches the blob.

## Why it is not a finding

The observation is true at the commit (kernel:src/arch/aarch64/boot/dtb_adapter/parse.rs:43 and kernel:src/arch/aarch64/mmu/pointer.rs:48-49). It has no security effect because at the only call site the MMU is still off, so the function returns the address unchecked for any length (pointer.rs:54-56), and a longer length would change nothing. The only party that chooses the address is the loader or firmware that has just jumped into the kernel, which already controls everything the kernel runs. No capsule, syscall, network or later device input reaches it. It is a comment-accuracy note worth fixing, and optionally a check against the RAM ranges once they are known.

## Routes tried

1. Checked the MMU state at the call: the control register is written with the MMU bit clear before Rust runs, and populate runs before the MMU is enabled.
2. Asked whether the suggested fix of passing the full length would help: not at this call, because the check is a pass-through with the MMU off.
3. Looked at other bounds: the blob reader rejects null, misaligned pointers and sizes above 2 MiB.
4. Looked for a lower-trust party that supplies the address: none, it comes only from the entry register.
5. Checked the published findings for a duplicate: none matches.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the release commit and compared it with the candidate's claim.
- Check was code reading and text search at the commit only; nothing was built, run or booted.
