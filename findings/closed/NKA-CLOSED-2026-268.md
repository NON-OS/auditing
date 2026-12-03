# NKA-CLOSED-2026-268: TLS CertificateVerify accepts rsa_pkcs1_sha256, a known limitation the project already documents

**Closed.** A candidate checked and refuted by a second, independent reviewer.

| | |
|---|---|
| Component | nonos_tls (CertificateVerify) |
| Location | kernel:userland/nonos_tls/src/ext_sigalgs.rs:28-32; kernel:userland/nonos_tls/src/cert_verify_msg/verify_cert_verify.rs:42 |
| Affected | release yes, main not checked, tested at b3dd1fa37ce2 |
| Reported | 2026-12-03 |
| Closed | 2026-12-03 |

## The claim

A candidate noted that the TLS client accepts the PKCS#1 v1.5 RSA scheme (0x0401) in CertificateVerify, which RFC 8446 does not allow in that message.

## Why it is not a finding

The conformance gap is true at the commit: 0x0401 is mapped to the RSA verifier (kernel:userland/nonos_tls/src/cert_verify_msg/verify_cert_verify.rs:42). The project already lists it as a known limitation (kernel:docs/security/tls-and-certificates.md:196). It has no security effect found: the signature is checked by a strict PKCS#1 verifier that builds the full expected block and compares it, not one that parses it, and the check covers the transcript hash. A party without the private key of a leaf that chains to a trusted root cannot produce an accepted signature under any scheme. A server holding that key can authenticate anyway, and the client accepting this scheme does not make the server sign anything extra, so no oracle is created. It is a conformance note worth fixing by refusing 0x0401 in CertificateVerify while keeping it for chain signatures.

## Routes tried

1. Traced the accept path: advertised in the signature algorithm list, which is allowed for certificate signatures, and accepted in CertificateVerify, which is the violation.
2. Checked whether the PKCS#1 check is lax enough for a forgery: by reading, no; the vendored verifier source was not re-read at this commit.
3. Checked downgrade and on-path attack: the transcript signature and the Finished check stop a party without the leaf key; not built or tested.
4. Checked for duplicates: it repeats the project's own documented limitation, and no published finding covers it.

## Evidence

Checked independently of the original write-up: yes.

- The check was code reading at the commit, done by a separate reader from the original author, in a detached read-only clone. Nothing was built, run or booted for this case.
- Every cited line was re-read at the commit before this write-up.
