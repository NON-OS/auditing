# NKA-CLOSED-2026-018: MSI enable and unbind on aarch64 do not check ownership, but no caller can pass vectors other than those the bind returned

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | aarch64 MSI layer (ITS and v2m) and the hardware broker IRQ bind |
| Location | kernel:src/arch/aarch64/gic/msi/route.rs:39-56; kernel:src/hardware/broker/irq/aarch64/message/close.rs:32-48; kernel:src/hardware/broker/irq/aarch64/message/open.rs:53-60 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The aarch64 MSI layer does not check that the device id and vectors passed to enable and unbind are the ones bind returned for that device, so a wrong vector could enable an unrouted LPI, free an LPI held by another device, or make the ITS command queue close permanently.

## Why it is not a finding

The low-level functions do not check ownership (kernel:src/arch/aarch64/gic/msi/route.rs:39-56), but the only callers are the broker message-bind files, and they pass only the vectors the kernel recorded. Unbind runs from close_vector only when bit i of the live mask is set (kernel:src/hardware/broker/irq/aarch64/message/close.rs:33) and clears it afterwards (close.rs:48), so a double unbind is refused. The live mask is set only after bind returned Ok, and enable is called after that bind on the same slice (kernel:src/hardware/broker/irq/aarch64/message/open.rs:53-60). A capsule names only a grant, never a vector or message id.

## Routes tried

1. Looked for a way for a capsule to choose vectors or a device id: the request carries only device id, flags and count, and the message id comes from the claimed function.
2. Tried a double unbind or unmap of a non-live vector: stopped by the live-bit test.
3. Tried enable before bind and a command to an unmapped ITS device: enable follows a successful bind, which maps the device.
4. Tried cleanup after a failed open: nothing is unbound when the live mask is zero.
5. Looked for other callers of the route functions: none outside the message module.
6. Not traced further: the retire behaviour of a shared ITS device while events remain. The permanent queue close after a command error was not tested on hardware.

## Evidence

Checked independently of the original write-up: yes.

- Read the code at the audited commit; nothing was built or run.
