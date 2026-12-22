# Security+ SY0-701 retention sheet

## Final assessment
December 22, 2026: 5/5 (100%), lab-specific Objective 1.4 assessment. Answers B, C, D, A, C. Correctly applied sender versus recipient key selection, hashing and tampering, request contents, revocation enforcement, and encrypted private key protection. This short assessment is not a predictor of the official scaled score.

| Concept | Remember |
|---|---|
| Rivest–Shamir–Adleman (RSA) encryption | Use the recipient's public key; decrypt with recipient's private key. |
| Digital signatures | Sign with sender's private key; verify with sender's trusted public key. Supports integrity, authenticity and non-repudiation when identity and key custody are reliable. |
| Secure Hash Algorithm 256-bit (SHA-256) | Fixed 256-bit digest, one-way, integrity compared to a trusted baseline; no confidentiality or proof of malware absence. |
| Hash-based Message Authentication Code (HMAC) | Keyed integrity and shared-secret authentication. |
| Advanced Encryption Standard (AES) | Symmetric encryption; one shared secret; efficient for bulk data. Encryption modes vary: encryption alone is not necessarily authenticated. |
| Certificate Signing Request (CSR) | Public key, requested identity, and signature; private key is never submitted. |
| Certificate Authority (CA) | Signs certificates; validation of a request is distinct from identity vetting. |
| Public Key Infrastructure (PKI) | Manages key pairs, certificates, issuers, trust, and certificate lifecycle. |
| Subject Alternative Name (SAN) | Names covered by a certificate; hostname match is separate from trusted issuer and dates. |
| Certificate Revocation List (CRL) | Signed published list of revoked certificate identifiers. |
| Online Certificate Status Protocol (OCSP) | Individual certificate status query; conceptual coverage only. |
| Key compromise | Revoke affected certificate and replace compromised key pair; reissue. New certificate does not automatically revoke old one. |

## Remaining retention priority — Objective 5.2
Business Impact Analysis (BIA):
- Recovery Time Objective (RTO): acceptable restoration time/downtime target.
- Recovery Point Objective (RPO): acceptable data-loss interval.
- Mean Time to Repair (MTTR): average repair duration.
- Mean Time Between Failures (MTBF): average operating time between failures.

Review cryptography through spaced mixed-domain quizzes, not additional immediate lab exercises. Resume Objective 4.1 material as the next exam curriculum checkpoint, in parallel with the separate Active Directory lab.

## Focused references
- [Professor Messer, Objective 1.4 and Objective 5.2 lessons in course index](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)
- [OpenSSL 3.0 manual: certificate management](https://docs.openssl.org/3.0/man1/openssl-ca/)
- [National Institute of Standards and Technology (NIST) contingency planning guidance](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
