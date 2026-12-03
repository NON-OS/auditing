# NKA-CLOSED-2026-198: A hot-plugged bridge's own bus-range registers drive a large fan-out of depart calls in the ACPI capsule

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | capsule_acpi (PCI hot-plug handling) |
| Location | kernel:userland/capsule_acpi/src/hotplug/remember.rs:36-38; kernel:userland/capsule_acpi/src/hotplug/state.rs:57-63; kernel:userland/capsule_acpi/src/hotplug/leave.rs:34-38; kernel:src/hardware/broker/acpi/depart.rs:59-64 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

The ACPI capsule stores the secondary and subordinate bus numbers a hot-plugged bridge reports in its own config space, and on departure or eject it expands them into every bus, device and function in that range and issues one kernel call per entry. A bridge reporting secondary 1 and subordinate 0xFF would cause about 65 thousand calls with no bound.

## Why it is not a finding

The observation is true at the commit: remember.rs:37 reads the subordinate register raw, state.rs:57-63 expands the range into every (bus, device, function) tuple, and leave.rs:34-38 issues one depart per tuple. The effect is bounded and transient. The range is at most the 8-bit bus space (about 65 thousand tuples, a few hundred kilobytes that are dropped after use), the kernel answers an absent function with Unknown and no side effect (depart.rs:59-64), and the cost is CPU time in the ACPI capsule's own service thread. Nothing is corrupted, leaked or gained. The party that can set the value is a physical device that a person plugs in, which can already disturb the platform in stronger ways, and legitimate firmware bus reservations produce the same fan-out without any attacker. It is a robustness note worth fixing: clamp the range to the parent bridge window and depart only the functions the kernel table lists. The refuter also noted a separate, unscored question for a later worker, whether such a range could cover another device's bus; that is not part of this closed case and was not confirmed.

## Routes tried

1. Checked whether the kernel clamps the bridge bus registers on read: it does not, the config byte is returned as read.
2. Checked the bound on the expansion: it is limited by the 8-bit bus range, and the heap is large enough that one device does not exhaust it. Docks that cover many devices at once were not traced.
3. Checked the side effects of the extra calls: for an absent function the kernel returns Unknown and changes nothing.
4. Checked who else can cause the same fan-out: a legitimate firmware bus reservation does, on real hardware.
5. Checked the published findings and the status board for the same item: no match. The per-call cost was not measured.

## Evidence

Checked independently of the original write-up: yes.

- A separate refuter read the candidate and the cited code at the commit and wrote the verdict.
- Check was code reading at the commit only. Nothing was built or run, and no timing or test harness was used.
- The cited lines were read again at the commit before this write-up; where a line number in the working notes had drifted, the line shown here is the one read.
