# Screenshot evidence index

27 original labeled screenshots from the Ubuntu lab, organized in execution order. Three filenames were normalized by removing duplicate-copy suffixes; the image pixels are unchanged. The captures show the isolated lab username, fictional incident report, and certificate subject details. Public key data, ciphertext, signatures, and certificate status are not private keys. No generated key material or passphrase is distributed. Some captures show failed attempts as part of the troubleshooting record.

| Evidence | Screenshot | Observation |
|---|---|---|
| 01 | [01-environment-verification.png](../screenshots/01-environment-verification.png) | Environment: standard user, host, working directory, and OpenSSL version. |
| 02 | [02-secure-directory-configuration.png](../screenshots/02-secure-directory-configuration.png) | Restricted workspace and file creation mask; owner-only directories. |
| 03 | [03-key-generation-pending-verification.png](../screenshots/03-key-generation-pending-verification.png) | Generation of separate analyst and manager keys; pending verification. |
| 04 | [04-private-key-validation.png](../screenshots/04-private-key-validation.png) | Both private keys pass mathematical validation. |
| 05 | [05-key-pair-correspondence-and-permissions.png](../screenshots/05-key-pair-correspondence-and-permissions.png) | Public key correspondence and owner-only file permissions. |
| 06 | [06-incident-report-creation.png](../screenshots/06-incident-report-creation.png) | Creation and inspection of the fictional 184-byte incident report. |
| 07 | [07-hash-generation-and-integrity-baseline.png](../screenshots/07-hash-generation-and-integrity-baseline.png) | SHA-256 digest and saved evidence baseline. |
| 08 | [08-automated-integrity-verification.webp](../screenshots/08-automated-integrity-verification.webp) | Automated comparison returns exit status 0. |
| 09 | [09-asymmetric-encryption.png](../screenshots/09-asymmetric-encryption.png) | Encryption with the manager public key; ciphertext size and byte inspection. |
| 10 | [10-wrong-key-decryption.webp](../screenshots/10-wrong-key-decryption.webp) | Wrong-key rejection and troubleshooting of command syntax. |
| 11 | [11-decryption-verification.png](../screenshots/11-decryption-verification.png) | Wrong-key rejection versus successful recovery with the manager private key. |
| 12 | [12-end-to-end-integrity.webp](../screenshots/12-end-to-end-integrity.webp) | Matching digest and byte-by-byte comparison of original and recovered report. |
| 13 | [13-digital-signature-creation.png](../screenshots/13-digital-signature-creation.png) | Detached 256-byte signature generated with the analyst private key. |
| 14 | [14-signature-verification.webp](../screenshots/14-signature-verification.webp) | Correct and incorrect public key signature tests. |
| 14b | [14b-signature-verification-complete.png](../screenshots/14b-signature-verification-complete.png) | Complete signature verification transcript. |
| 15 | [15-pre-tampering-baseline.png](../screenshots/15-pre-tampering-baseline.png) | Controlled working copy verifies before intentional tampering. |
| 16 | [16-tampering-detection.png](../screenshots/16-tampering-detection.png) | Both copies remain 184 bytes; digest changes and signature verification fails. |
| 17 | [17-original-evidence-revalidation.png](../screenshots/17-original-evidence-revalidation.png) | Preserved original and recovered evidence pass integrity validation. |
| 18 | [18-certificate-request.png](../screenshots/18-certificate-request.png) | Signed certificate request and request signature validation. |
| 19 | [19-embedded-public-key-validation.png](../screenshots/19-embedded-public-key-validation.png) | Embedded public key matches original analyst key. |
| 20 | [20-certificate-request-inspection.png](../screenshots/20-certificate-request-inspection.png) | Certificate request fields, public key, and signature inspection. |
| 21 | [21-ca-initialization.png](../screenshots/21-ca-initialization.png) | Local authority directory initialization and encrypted root key validation. |
| 22 | [22-root-certificate.webp](../screenshots/22-root-certificate.webp) | Self-signed root certificate; issuer, subject, validity and critical extensions. |
| 23 | [23-certificate-issuance-and-trust.png](../screenshots/23-certificate-issuance-and-trust.png) | Certificate issuance, explicit root trust, and default trust rejection. |
| 24a | [24a-certificate-revocation.png](../screenshots/24a-certificate-revocation.png) | Simulated key compromise; certificate database status updated to revoked. |
| 24b | [24b-revocation-list.png](../screenshots/24b-revocation-list.png) | Signed revocation list records serial 1000 and Key Compromise. |
| 24c | [24c-revocation-enforcement.png](../screenshots/24c-revocation-enforcement.png) | Certificate accepted without status check, rejected with revocation enforcement. |
