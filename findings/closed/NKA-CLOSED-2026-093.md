# NKA-CLOSED-2026-093: The terminal restarts a Linux run with network access on an exit status, but the kernel refuses the restart without a ticket only the personality can write

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | terminal capsule and Linux personality network ticket |
| Location | kernel:src/userspace/tool_capsules/linux_terminal.rs:43-56 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate suspected that the terminal capsule re-runs a Linux program as a network-enabled run whenever the child exits with a special status, without itself checking that the program's policy grants anonymous network access, so a guest could gain network it was not granted.

## Why it is not a finding

The terminal does restart on the exit status alone (kernel:userland/capsule_terminal/src/jobs/net_ask.rs:39-45; kernel:userland/capsule_terminal/src/jobs/net_again.rs:21-35), but the kernel refuses to start the network tool without a ticket. The run is refused with an invalid-argument error unless the arguments name box destinations or a ticket is held (kernel:src/userspace/tool_capsules/linux_terminal.rs:43-56; kernel:src/userspace/tool_capsules/run.rs:41-46). Only the Linux terminal personality, asking for itself, can write the ticket (kernel:src/syscall/microkernel/linux_run_net.rs:39-47; kernel:src/userspace/capsule_linux/term_ticket.rs:36-48), and it records the parent terminal and the argument list the kernel set at spawn. The ticket is used up on the first check and must match byte for byte (kernel:src/userspace/capsule_linux/term_ticket_rule.rs:36-38). The personality asks only after it binds the program and the policy mask grants anonymous network access (kernel:userland/capsule_linux/src/linux/run_net.rs:36-49,56-72; kernel:userland/capsule_linux/src/linux/app/rules.rs:53-59).

## Routes tried

1. Exited a guest with the status without the personality asking for a ticket: the kernel finds no ticket and refuses, and the terminal handles the refusal (kernel:userland/capsule_terminal/src/jobs/net_again.rs:41-43).
2. Looked at the status constant (kernel:userland/libc/src/linux_ask_net.rs:23): it is wider than an 8-bit Linux exit code, so it is doubtful a guest can produce it; not traced, and not needed given the ticket.
3. Tried to make the personality ask without the grant: the ask depends on the policy mask the personality bound, not on guest input, and the network role binds the policy again and refuses a program whose mask lacks the grant (kernel:userland/capsule_linux/src/linux/app/rules.rs:57; kernel:userland/capsule_linux/src/linux/run_net.rs:40-42).
4. Looked at the box path, where the user types the destinations: outside this candidate's adversary, and a boxed run is held to the box's list (kernel:src/userspace/tool_capsules/linux_terminal.rs:36-41).
5. Checked the published findings and closed cases for a duplicate: none.
6. Not checked: how a guest exit status maps to the personality's exit code, and whether a guest can issue native syscalls from inside the personality. That is a personality isolation question.

## Evidence

Checked independently of the original write-up: yes.

- Code was read only at the audited commit. Nothing was built or run.
- Did not run a program in the Linux personality under emulation.
