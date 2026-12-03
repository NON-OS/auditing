# NKA-CLOSED-2026-026: Unchecked arithmetic in ELF stack, symbol, TLS and process-image helpers has no reachable caller with attacker values

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ELF loader helpers |
| Location | kernel:src/elf/loader/core/parse_dynamic/tls.rs:34-40; kernel:src/elf/tls/info/state.rs:50-57; kernel:src/elf/loader/core/loader/load_entry_into.rs:20-43; kernel:src/elf/process/image/memory.rs:25-30; kernel:Cargo.toml:1630-1641 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

Several ELF helpers do plain add and subtract on values from an ELF or launcher argument, and the release profile has overflow checks on, so an out-of-range value could abort the kernel.

## Why it is not a finding

The one live constructor, the TLS info builder, checks the same sums first with checked_add (kernel:src/elf/loader/core/parse_dynamic/tls.rs:35-39), so the later sizing functions cannot overflow for a value it builds. The spawn path loads through load_entry_into, which does not parse PT_TLS at all (kernel:src/elf/loader/core/loader/load_entry_into.rs:20-43). The process builder, symbol lookup, library manager and elf stack layers have no caller outside src/elf, and the spawn path builds the user stack elsewhere.

## Routes tried

1. Checked the TLS sizing against the loader checks: the sums are covered.
2. Searched for callers of variable_offset, allocation_size and total_size_with_tcb outside the TLS module: none.
3. Searched for callers of the process builder, symbol lookup, library manager and elf stack setup: none outside src/elf.
4. Read the live spawn chain to the loader: it reaches no unchecked site with attacker values.
5. Not run: nothing was built or booted.

## Evidence

Checked independently of the original write-up: yes.

- Read the code and searched callers at the audited commit; nothing was built or run.
