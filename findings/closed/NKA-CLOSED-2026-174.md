# NKA-CLOSED-2026-174: The boot nonce rests on weak timing entropy when the CPU has no hardware random source, but no secrecy decision relies on it

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | boot entropy and kernel address randomisation |
| Location | kernel:src/memory/kaslr/manager/entropy.rs:36-59; kernel:src/memory/kaslr/manager/nonce.rs:53-54; kernel:src/kernel_core/init/entry/init_boot_entropy.rs:33-38 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate said that on a CPU without RDRAND or RDSEED the boot nonce comes only from timer jitter, so the stack canary, allocator seed and derived values could be guessed.

## Why it is not a finding

The observation is true at the commit: the pool starts at a public constant (kernel:src/memory/kaslr/manager/state.rs:21), is mixed with a timer product and optional hardware draws, and the nonce is an invertible function of it. It has no demonstrated security effect because no consumer enforces a decision. The only stack canary checker has no caller (kernel:src/memory/hardening/manager/api.rs:43). The allocator seed is stored and never read, and frame allocation is a deterministic scan (kernel:src/memory/phys/allocator/alloc.rs:39-51). The subkey derivation is only checked for a non zero result (kernel:src/memory/kaslr/manager/integrity.rs:43-58). The memory proof check that uses the nonce has no caller (kernel:src/memory/proof/manager/api_info.rs:58-62). No syscall was found that returns the nonce. One correction to the candidate: kaslr::init does not overwrite the nonce at this commit, since its only caller path has no caller. It would become more important if any consumer goes live, so mixing in a firmware seed is worth doing.

## Routes tried

1. Traced each consumer of the nonce: canary, allocator seed, subkey derivation, memory proof. None enforces a decision.
2. Checked the hardware draw retries (kernel:src/arch/x86_64/cpu_random/read.rs) and that a failure is logged and boot continues.
3. Looked for a syscall that exposes the nonce or a value derived from it: none found, not traced exhaustively.
4. Compared with the published findings list: nothing on boot entropy. No entropy was measured and nothing was booted.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the cited code at the audited commit; the check was code reading and nothing was run or built.
- The cited lines were read again at the commit while writing this case. No timing, hardware or boot test was done.
