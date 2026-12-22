# Cryptography & Digital Trust with OpenSSL

**Darrett Timmons · Cybersecurity & IT Support Portfolio · Completed December 2026**

A hands-on Ubuntu security lab demonstrating how confidential incident evidence can be encrypted, authenticated, validated for integrity, and governed through a local certificate authority. The project is aligned with CompTIA Security+ SY0-701 Objective 1.4 (cryptographic solutions).

> **Scope:** A controlled educational simulation, not a production deployment. All incident data is fictional; the analyst, manager and root authority operate within one Linux account. No private keys, passphrases, or generated credential files are distributed in this repository.

## Project at a glance

| Environment | Implementation |
|---|---|
| Platform | Ubuntu virtual machine in Oracle VirtualBox |
| Cryptographic toolkit | OpenSSL 3.0.13 (reported by lab environment) |
| Analyst and manager | Independent 2,048-bit Rivest–Shamir–Adleman (RSA) key pairs |
| Confidentiality | RSA with Optimal Asymmetric Encryption Padding (OAEP) and Secure Hash Algorithm 256-bit (SHA-256) |
| Integrity | SHA-256, byte-by-byte comparison, digital signature verification |
| Digital trust | 4,096-bit encrypted root key, self-signed root certificate, certificate issuance and revocation |
| Evidence | 27 labeled screenshots documenting the lab and troubleshooting |

![Lab architecture](diagrams/01-lab-architecture.png)

## Result highlights

| Experimental control | Verified outcome |
|---|---|
| Encrypt / decrypt incident report | 184-byte plaintext → 256-byte ciphertext → 184-byte recovered plaintext |
| Wrong private key | Decryption rejected (exit status 1) |
| Correct private key | Decryption succeeded (exit status 0); original and recovered reports identical |
| Signature with correct public key | Verified OK (exit status 0) |
| Signature with wrong public key | Verification failure (exit status 1) |
| Single-character modification | Both reports remained 184 bytes; 133 of 256 digest bits differed; original signature failed |
| Original evidence after tampering | Hash, signature and byte-by-byte comparison passed |
| Certificate request | Request self-signature validated; extracted public key matched original byte-for-byte |
| Certificate trust | Verification accepted with explicit root; rejected without a trusted issuer (error 20) |
| Revocation enforcement | Revoked certificate accepted without status checking; rejected with revocation checking (error 23, exit status 2) |

## 1. Secure workspace and independent keys

The project began with a non-root Ubuntu account and a restricted workspace. Directory mode 700 and a file creation mask of 077 limited access to newly created lab objects. Private key files used mode 600. Both independently generated RSA key pairs passed mathematical checks; public components were compared against their saved counterparts.

**Evidence:** [Environment verification](screenshots/01-environment-verification.png) · [Secure permissions](screenshots/02-secure-directory-configuration.png) · [Key pair validation](screenshots/05-key-pair-correspondence-and-permissions.png)

## 2. Confidentiality: protect an incident report

A fictional 184-byte incident report was hashed to establish a baseline and encrypted with the manager's public key. A deliberate wrong-key test failed; the manager's private key recovered the original data. Both SHA-256 and a byte-by-byte file comparison confirmed preservation of the report.

![Encryption and decryption workflow](diagrams/02-encryption-and-decryption.png)

**Evidence:** [Ciphertext inspection](screenshots/09-asymmetric-encryption.png) · [Positive and negative decryption](screenshots/11-decryption-verification.png) · [End-to-end integrity](screenshots/12-end-to-end-integrity.webp)

**Lesson:** Encrypt for the recipient, decrypt with the recipient's corresponding private key. Direct RSA encryption was used only for this small message; production systems generally use hybrid or authenticated encryption protocols.

## 3. Authenticity: sign and verify evidence

The analyst signed the original report with the analyst's private key. The 256-byte detached digital signature was checked against the recovered report. Verification succeeded with the analyst's public key and failed when the manager's public key was supplied.

![Digital signature workflow](diagrams/03-digital-signatures.png)

**Evidence:** [Signature creation](screenshots/13-digital-signature-creation.png) · [Signature verification](screenshots/14b-signature-verification-complete.png)

**Lesson:** Signing follows the sender; encryption follows the recipient. A signature provides evidence of integrity and origin relative to a trusted verification key, not confidentiality.

## 4. Integrity: detect controlled tampering

An experimental copy was made and verified before editing. The incident identifier changed from IR-001 to IR-002 while the file size remained 184 bytes. The observed SHA-256 digests differed in 133 of 256 bit positions (52.0%, calculated from E016); verification of the original signature failed under the correct public key. Final checks confirmed the original and recovered reports remained unchanged.

![Tampering experiment](diagrams/04-tampering-detection.png)

**Evidence:** [Pre-tampering baseline](screenshots/15-pre-tampering-baseline.png) · [Tampering detected](screenshots/16-tampering-detection.png) · [Original evidence revalidated](screenshots/17-original-evidence-revalidation.png)

**Lesson:** Matching sizes alone cannot establish integrity; a trusted hash baseline or digital signature can detect modification. A matching hash does not establish whether a file is safe to execute.

## 5. Digital trust: issue and revoke a certificate

The analyst generated a Certificate Signing Request (CSR) using an existing key pair. Verification demonstrated possession of the private key at signing; extracted public key data matched the existing public key. A local root Certificate Authority (CA) was initialized with an encrypted 4,096-bit RSA key and a self-signed root certificate. A minimal OpenSSL CA configuration supported issuance and revocation of the analyst's end-entity signing certificate.

The issued certificate verified only when the local root was explicitly trusted. The certificate was then revoked for **simulated key compromise**, recorded in the Certificate Revocation List (CRL), and rejected when revocation was enforced.

![Public Key Infrastructure and revocation](diagrams/05-certificate-trust-and-revocation.png)

**Evidence:** [Certificate request](screenshots/18-certificate-request.png) · [Embedded key comparison](screenshots/19-embedded-public-key-validation.png) · [Root certificate](screenshots/22-root-certificate.webp) · [Issuance and trust](screenshots/23-certificate-issuance-and-trust.png) · [Revocation list](screenshots/24b-revocation-list.png) · [Enforcement](screenshots/24c-revocation-enforcement.png)

**Lesson:** Expiration, issuer trust and revocation are separate checks. Online Certificate Status Protocol (OCSP) was studied conceptually; no OCSP responder was deployed.

## Troubleshooting and transferable skills

| Issue | Action taken |
|---|---|
| Virtual machine became unresponsive | Restarted and checked existing key files and key integrity rather than regenerating unnecessarily. Recurring soft-lockup warnings were observed; host sleep was a plausible but unconfirmed cause. |
| OpenSSL command typos | Read error messages, distinguished syntax failures from expected cryptographic rejections, corrected command options and repeated the test. |
| Certificate configuration errors | Corrected section names, setting names, identity attributes, and extension spelling; verified successful issuance and trust. |
| Encrypted root key could not be opened | Retried passphrase entry and verified the underlying key remained valid. |

This workflow mirrors my Clever district-onboarding troubleshooting experience: isolate the failing component, validate configuration and dependencies, correct the issue, and confirm the actual result. It also applies principles from my physical security evidence-collection work: preserve originals, use controlled working copies, and document verification.

## Security+ alignment and limitations

- **Objective 1.4:** encryption, hashing, digital signatures, certificates, Public Key Infrastructure (PKI), and key protection.
- **Supporting concepts:** confidentiality, integrity and availability; least privilege; secure configuration; evidence preservation and incident response.
- Final lab-specific assessment: **5/5 correct**. This is not an official CompTIA exam score or certification claim.
- Single virtual machine and Linux account; no real role isolation, independent identity vetting, network transfer, complete forensic chain of custody, or production key-management system.
- Analyst and manager keys were unencrypted laboratory keys protected by file permissions; the root key was encrypted. No root certificate was installed into the system trust store.
- No real compromise occurred; revocation was a controlled simulation. The project does not establish production cryptographic assurance.

## Repository guide

- [Reproducible command notes](docs/commands.md) — core commands and configuration, organized by stage.
- [Full evidence index](docs/evidence-index.md) — all 27 screenshots and their findings.
- [Career and interview notes](docs/career-notes.md) — resume-ready bullets and short interview explanations.
- [Security+ retention notes](docs/security-plus-review.md) — high-yield concepts and remaining review priorities.
- [Diagrams](diagrams/) — original, exportable visual summaries (PNG and SVG).

## Further reading

- [Professor Messer – Security+ SY0-701 course](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)
- [OpenSSL 3.0 documentation](https://docs.openssl.org/3.0/)
- [National Institute of Standards and Technology (NIST) Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [Request for Comments (RFC) 5280 – Internet X.509 Public Key Infrastructure](https://www.rfc-editor.org/rfc/rfc5280)

*Personal learning project; no affiliation with or endorsement by CompTIA, Clever, or OpenSSL.*
