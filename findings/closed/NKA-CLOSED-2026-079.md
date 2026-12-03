# NKA-CLOSED-2026-079: Virtio RNG driver fill operation has no caller check, but only the kernel can send to it and nothing consumes its bytes at this commit

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_driver_virtio_rng server |
| Location | kernel:userland/capsule_driver_virtio_rng/src/server/runner.rs:40-56; kernel:userland/capsule_driver_virtio_rng/src/server/handlers/fill.rs:37-54; kernel:userland/capsule_driver_virtio_rng/src/protocol/endpoint.rs:21 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The candidate said the virtio random-number driver answers OP_FILL_RANDOM with no caller check and replies to a fixed kernel endpoint, and asked whether a host-controlled device could be the only entropy source for a consumer.

## Why it is not a finding

No capsule can send to the driver: it is held to the kernel-only list, which is empty (kernel:src/services/registry/held_table.rs:42, kernel:src/services/registry/held_lists.rs:28), enforced by name at kernel:src/syscall/microkernel/ipc/send_address.rs:53-57 and by pid at kernel:src/syscall/microkernel/ipc/send_to_pid.rs:48 through the inbox hold (kernel:src/services/registry/peers_inbox.rs:29-34). The only consumer, the kernel client (kernel:src/hardware/virtio_rng_capsule/client/fill_random.rs:27-52), has no caller outside its own module except the spawn plan (kernel:src/userspace/init/spawn_plan/drivers_virtio_io.rs:24-28), and the kernel random generator does not draw from it (kernel:src/crypto/util/rng/global/generate.rs). So bytes chosen by a hostile device reach no key or nonce at this commit. Informational design note: if the client is ever wired into the kernel generator, mix it in as one input and never as the sole source.

## Routes tried

1. Capsule sends OP_FILL_RANDOM by name or pid: refused, the held list is empty (kernel:src/services/registry/held_gate.rs:31-40).
2. Capsule forges a reply to feed the kernel client: moot, the client has no caller.
3. Hostile device biases entropy: the bytes go only to the unused client.

## Evidence

Checked independently of the original write-up: yes.

- An independent check read the cited code at the release commit; the check was code reading and nothing was run.
- The cited lines were read again at the commit when this record was written.
