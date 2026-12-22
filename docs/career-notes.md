# Career positioning | Darrett Timmons

## Resume project entry (choose two or three bullets)

**OpenSSL Cryptography & Digital Trust Lab | Personal Cybersecurity Project**

- Implemented and validated RSA public-key encryption, SHA-256 hashing and detached digital signatures in an Ubuntu virtual machine, testing both successful operations and wrong-key rejection.
- Built a local Public Key Infrastructure (PKI) with an encrypted root Certificate Authority (CA) key, issued and revoked a signing certificate, and demonstrated revocation enforcement using a Certificate Revocation List (CRL).
- Simulated evidence tampering, detecting a one-character modification without a file-size change; confirmed preservation of original evidence using byte comparisons, hashes and signature verification.

## Short project summary for portfolio or LinkedIn

I built a controlled Linux cryptography lab to demonstrate how organizations protect confidential information and establish trust. Using OpenSSL, I generated independent asymmetric key pairs, encrypted and recovered a simulated incident report, validated digital signatures, detected document tampering, and implemented a local certificate issuance and revocation workflow. I documented positive and negative tests, configuration troubleshooting, and verified results to connect Security+ concepts with practical IT support and security operations skills.

## Interview talking points

**“Tell me about a technical project you completed.”**
- Goal: protect a simulated incident report and verify its authenticity.
- Tools: Ubuntu, VirtualBox, OpenSSL, Linux command line.
- Actions: created restricted workspace, generated independent key pairs, tested encryption/decryption and signing/verification, then created a local certificate authority and tested revocation.
- Result: recovered the original report byte-for-byte, detected intentional tampering, and demonstrated rejection of revoked certificates when revocation checking was enabled.
- Lesson: different controls solve different security problems; validate intended behavior instead of assuming a successful command establishes security.

**“Tell me about a time you troubleshot a problem.”**
- During certificate issuance, OpenSSL returned errors identifying configuration variables and extensions.
- Examined the configuration, corrected section-name and spelling inconsistencies, and retried without resetting the existing keys or certificate database.
- Validated that the certificate was issued and verified against the explicitly supplied root.
- Connect to Clever: identifying integration/configuration errors, checking data and logs, and confirming a successful outcome rather than restarting completed work.

**“How does your previous security experience relate to cybersecurity?”**
- Technical evidence collection taught me the value of documenting an event accurately and preserving original material.
- The lab applied this digitally by making a working copy, establishing a hash baseline, changing one character and validating that the original remained unchanged.
- This supports an entry-level security operations, technical support, or help desk discussion of evidence preservation, integrity and systematic validation.

## Accuracy guardrails
Describe this as a **personal lab**, not a production deployment or paid cybersecurity role. Do not claim that Security+ has been earned, that a live OCSP responder was deployed, or that the lab established independent user identities. Use the GitHub repository link after publishing the files.
