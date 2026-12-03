# NKA-CLOSED-2026-121: The device tree reader sizes its slice from the blob header, and the boot callers do not prove the whole span is mapped

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | device tree reader and boot adapters |
| Location | kernel:src/arch/fdt/raw.rs:29-51; kernel:src/arch/aarch64/boot/dtb_adapter/parse.rs:43-54; kernel:src/arch/riscv64/boot/dtb_adapter/parse.rs:21-27 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said Fdt::from_ptr builds a slice of up to 2 MiB from the totalsize in the blob's own header after proving only the first 40 bytes readable, so a blob claiming a large size could make the kernel read unmapped memory.

## Why it is not a finding

The gap is true at the commit. kernel:src/arch/fdt/raw.rs:42-50 caps totalsize at 2 MiB (kernel:src/arch/fdt/limits.rs:21) and then slices that many bytes, with the safety contract left to the caller. On aarch64 the caller checks one byte with the MMU off, where ram_span accepts any address (kernel:src/arch/aarch64/mmu/pointer.rs:53-56); riscv64 checks nothing (kernel:src/arch/riscv64/boot/dtb_adapter/parse.rs:21-27). It has no security effect because the only party that writes totalsize is the party that chooses the blob address, firmware or boot media, and that party can already point the pointer at unmapped space or a device window with the same result. The length adds no capability. No capsule, syscall or network input reaches it; it runs once at boot. It is a safety-contract wording gap worth fixing by checking the span against RAM.

## Routes tried

1. Checked whether ram() or ram_span checks the span: only one byte, and not at all with the MMU off.
2. Looked for a later check of the blob range before the first read: the range is recorded after from_ptr, so it is too late.
3. Asked whether the totalsize writer has more power than the pointer chooser: no.
4. Checked status and published records for a duplicate: none.

## Evidence

Checked independently of the original write-up: yes.

- A separate reviewer read the cited code at the release commit and traced callers and entry paths by code reading.
- Nothing was built or run for this check; no boot, no emulator, no test harness.
