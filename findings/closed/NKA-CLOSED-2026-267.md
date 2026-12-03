# NKA-CLOSED-2026-267: TLS record and ClientHello lengths are truncated to 16 bits and the keep-alive request is not chunked, which only fails one request in the shipped browser

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_tls, capsule_browser (keep-alive request) |
| Location | kernel:userland/nonos_tls/src/record_seal.rs:29-35; kernel:userland/nonos_tls/src/application_request.rs:25-27; kernel:userland/capsule_browser/src/browser/fetch/reuse.rs:36-44 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the TLS record sealer casts the body length to a 16 bit value before adding the tag length, and the follow-up request path does not split bodies into 16 KiB records, so a very large request wraps the length field or panics under overflow checks.

## Why it is not a finding

The truncation is true at the commit (kernel:userland/nonos_tls/src/record_seal.rs:35) and the follow-up request is passed to the sealer without chunking (kernel:userland/nonos_tls/src/application_request.rs:25-27), while the handshake flight path chunks. A request above about 64 KiB can be built from cookies, since cookie limits allow more than 200 KB for one domain. The claimed panic does not occur in the shipped browser: its release profile has no overflow checks (kernel:userland/capsule_browser/Cargo.toml, release profile), so the length wraps. The server then reads a short record, fails the authentication check and closes the connection, so one fetch fails. There is no memory effect on the client, and the remaining bytes are ciphertext the attacker cannot shape, so no request smuggling. The parties who can cause it, the site itself or a sibling subdomain setting cookies, can already break that site's requests by cookie stuffing. It is a robustness note worth fixing by chunking at 2^14 and by using checked conversions for every length field.

## Routes tried

1. Checked the arithmetic and the unchunked path: both hold.
2. Checked whether a request that large can be built: yes by reading the cookie caps, and no upstream cap under 16 KiB exists.
3. Checked whether it panics: not in the release capsule, since overflow checks are off; a development build would abort the browser capsule.
4. Checked the host name length variant: a host over about 65 KB cannot resolve as a DNS name; whether a proxy path skips that was not traced.
5. Checked for duplicates: none among the published findings.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
