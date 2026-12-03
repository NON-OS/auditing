# NKA-CLOSED-2026-143: UEFI runtime services validation trusts the table's own header_size, but nothing calls it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | x86_64 UEFI module, runtime services table |
| Location | kernel:src/arch/x86_64/uefi/tables/header.rs:40-48; kernel:src/arch/x86_64/uefi/tables/runtime.rs:47-57; kernel:src/arch/x86_64/uefi/manager/init.rs:31-47 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said validating the UEFI runtime services table builds a slice whose length is the header_size read from that same table, checked only for a lower bound, so a forged table could make the kernel read far past it.

## Why it is not a finding

The observation is true at the commit. Only header_size >= 24 is checked before core::slice::from_raw_parts uses it as a length (kernel:src/arch/x86_64/uefi/tables/header.rs:42-48), and the pointer alignment is not checked (kernel:src/arch/x86_64/uefi/tables/runtime.rs:52). It has no security effect because UefiManager::init has no caller (it is reached only from kernel:src/arch/x86_64/uefi/api.rs:25-27, which nothing calls) and no boot handoff field carrying a runtime services address was found. The party that could place a forged table is the loader, firmware or boot media, and the threat model already gives that party full control of the kernel image. The result would be at worst a boot fault or hang, with only a checksum comparison on the read data and no disclosure channel. It is a robustness note worth fixing: bound header_size to the expected table size and check alignment, or delete the module.

## Routes tried

1. Read init, validate and the header check and confirmed the lower-bound-only check.
2. Searched for callers of uefi::init and for any use of runtime_services_addr outside the module: none.
3. Considered the public signature value as authentication: it is not secret, but the only party who controls the address already controls the boot chain.
4. Checked for a duplicate: no published finding covers this module.

## Evidence

Checked independently of the original write-up: yes.

- An independent reviewer read the candidate and the cited code at the release commit; the check was code reading at the commit and nothing was run.
- Searches for callers and duplicates were done with text search over the source tree at the commit.
