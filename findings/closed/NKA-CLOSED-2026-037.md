# NKA-CLOSED-2026-037: USB-C mailbox base from firmware resource data added to offsets without overflow check

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | ACPI capsule USB-C controller mailbox |
| Location | kernel:userland/capsule_acpi/src/typec/ppm.rs:44-53 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The ACPI capsule takes the UCSI mailbox base and length from the device's resource data and adds fixed offsets with plain additions. A base near 2^64 could wrap and make the capsule ask for a low physical address chosen by firmware.

## Why it is not a finding

The extent is checked before any offset is added. The window parser keeps a range only if base plus length does not overflow (kernel:userland/nonos_aml/src/platform_device/windows.rs:49), the mailbox is taken only when its length is at least 0x30 (kernel:userland/capsule_acpi/src/typec/find.rs:51, kernel:userland/nonos_ucsi/src/layout.rs:29), and every offset plus width used is at most 0x20. So the sum cannot wrap. Even a wrapped or direct low address is bounded by the kernel grant rule, which refuses any memory kind other than reserved, ACPI NVS, ACPI reclaim or unmapped (kernel:src/hardware/broker/acpi/rule/facts.rs:43-48; kernel:src/hardware/broker/acpi/memory_grant.rs:41-48).

## Routes tried

1. Checked the wrap in base plus offset against windows.rs:49, find.rs:51 and the layout constants: it cannot occur.
2. Checked the page fallback in kernel:userland/capsule_acpi/src/host/windows.rs:55-64: it uses checked_add and asks only for the pages touched, each through the kernel rule.
3. Checked firmware naming a RAM or kernel address directly: refused by the memory kind check. What the protected range check covers was not re-verified.
4. Checked the capsule release profile: no overflow checks set, which does not matter given the bound.

## Evidence

Checked independently of the original write-up: yes.

- Code reading at the audited commit only. Nothing was built or run.
- Residual: optional hardening. Use checked_add in ppm.rs so the invariant does not depend on windows() and MAILBOX_MIN staying in step.
