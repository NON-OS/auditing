# NKA-CLOSED-2026-246: Unsigned fetched Nym node list is admitted and its time-based epoch is compared with later directories

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | Nym mixnet capsule, topology |
| Location | kernel:userland/capsule_net_nym/src/topology/admissible.rs:41-46 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A node list fetched over the network is admitted with no signature, and its epoch, taken from the wall clock, makes later signed directories refuse as stale.

## Why it is not a finding

Two parts. First, an unsigned fetched list is admitted (admissible.rs:41-46), and the code comment at admissible.rs:35-40 is wrong against a hostile list that names attacker-run hops together with their keys, because the hop keys come from the same list. Only the party that answers the directory request can do this, after the TLS chain is checked against the configured host before the request (kernel:userland/capsule_net_nym/src/directory_sync/fetch_at.rs:51-57 and roles.rs:35-43). That party is the directory authority the design trusts, so it is the trust root, not a bypass. Second, the stale refusal of a signed directory (kernel:userland/capsule_net_nym/src/topology/store.rs:40-42) never meets a signed directory at this commit, because installing one needs the admin check (kernel:userland/capsule_net_nym/src/server/handlers/set_topology.rs:25 and sync_directory.rs:28), which resolves to a service name that no capsule is spawned under and that the registry refuses (kernel:userland/capsule_net_nym/src/server/authz.rs:23-39, kernel:userland/kernel_proofs/src/registry_names/form_tests.rs:40). The remaining clock-skew route would at most turn a transient skew into a mixnet outage for one boot, for a party that can already drop mixnet traffic, and was not traced end to end. Worth fixing: correct the comment, and do not use the wall clock as the epoch.

## Routes tried

1. Followed the fetched list to its only source and found it is fetched over TLS from the configured directory host.
2. Followed every caller of the signed install path and found each is behind the admin check, which no capsule can satisfy at this commit.
3. Read the replacement rule that prefers the fetched list over the image list and found it is by design (kernel:userland/capsule_net_nym/src/topology/fetched.rs:29-34).
4. Traced a clock-skew route through the time offset and the SNTP client. Not completed end to end. The added effect over an on-path party dropping traffic is small.
5. Checked the list of published findings for the same issue. None matches.

## Evidence

Checked independently of the original write-up: yes.

- A second reviewer re-read the cited code at the release commit in a read-only checkout and compared it with the candidate's claim.
- The check was code reading only. Nothing was built, run or disassembled.
