# Technical command notes

These are consolidated, screenshot-friendly commands reflecting the completed educational lab. They are documentation, not an unattended deployment script. Run only in a fresh isolated Ubuntu lab; do not repeat initialization or generation on an existing workspace. Prompts require user-managed passphrases, never recorded here. Exit-status commands must immediately follow the operation being tested.

## 1. Environment and permission hardening

```bash
whoami
hostname
pwd
openssl version
mkdir -m 700 ~/cryptography-lab
cd ~/cryptography-lab
umask 077
mkdir analyst manager shared certificates evidence
ls -ld . */
```

`umask 077` removes group/other permission bits from new files; it is session-specific and does not change existing files.

## 2. Independent key pairs

```bash
openssl genpkey \
-algorithm RSA \
-out analyst/private.pem \
-pkeyopt rsa_keygen_bits:2048
openssl pkey \
-in analyst/private.pem -pubout \
-out analyst/public.pem
openssl genpkey \
-algorithm RSA \
-out manager/private.pem \
-pkeyopt rsa_keygen_bits:2048
openssl pkey \
-in manager/private.pem -pubout \
-out manager/public.pem
ls -l analyst/ manager/
openssl pkey -in analyst/private.pem -check -noout
openssl pkey -in manager/private.pem -check -noout
openssl pkey -in analyst/private.pem -pubout | openssl dgst -sha256
openssl pkey -pubin -in analyst/public.pem -pubout | openssl dgst -sha256
openssl pkey -in manager/private.pem -pubout | openssl dgst -sha256
openssl pkey -pubin -in manager/public.pem -pubout | openssl dgst -sha256
```

The two hash outputs for each key pair matched. The keys were distinct across identities. Never display or distribute private key contents.

## 3. Incident report and hash baseline

```bash
nano analyst/incident-report.txt
cat analyst/incident-report.txt
ls -l analyst/incident-report.txt
wc -c analyst/incident-report.txt
openssl dgst -sha256 analyst/incident-report.txt
openssl dgst -sha256 analyst/incident-report.txt > evidence/incident-report.sha256
cat evidence/incident-report.sha256
ls -l evidence/incident-report.sha256
openssl dgst -sha256 analyst/incident-report.txt | diff - evidence/incident-report.sha256
echo $?
```

The 184-byte fictional report is documented in E006. Preserve the original digest; redirection overwrites the destination. On repeat visits use `cd ~/cryptography-lab` and `umask 077` without overwriting the baseline.

## 4. Encryption and decryption

```bash
openssl pkeyutl -encrypt \
-pubin -inkey manager/public.pem \
-in analyst/incident-report.txt \
-out shared/incident-report.enc \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
ls -l shared/incident-report.enc
wc -c shared/incident-report.enc
xxd shared/incident-report.enc

# Negative test: deliberately supply the wrong key.
openssl pkeyutl -decrypt \
-inkey analyst/private.pem \
-in shared/incident-report.enc \
-out analyst/failed-decryption.txt \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
echo $?
ls -l analyst/failed-decryption.txt

# Positive test: correct recipient private key.
openssl pkeyutl -decrypt \
-inkey manager/private.pem \
-in shared/incident-report.enc \
-out manager/decrypted-report.txt \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
echo $?
cat manager/decrypted-report.txt
wc -c manager/decrypted-report.txt
openssl dgst -sha256 manager/decrypted-report.txt
cat evidence/incident-report.sha256
cmp -s analyst/incident-report.txt manager/decrypted-report.txt
echo $?
ls -l manager/decrypted-report.txt
```

Optimal Asymmetric Encryption Padding (OAEP) with Secure Hash Algorithm 256-bit (SHA-256) and Mask Generation Function 1 (MGF1) was used for the small document. The 2,048-bit RSA key permits at most 190 plaintext bytes with these settings.

## 5. Detached signature and controlled verification

```bash
openssl dgst -sha256 \
-sign analyst/private.pem \
-out shared/incident-report.sig \
analyst/incident-report.txt
echo $?
ls -l shared/incident-report.sig
wc -c shared/incident-report.sig
xxd shared/incident-report.sig

openssl dgst -sha256 \
-verify analyst/public.pem \
-signature shared/incident-report.sig \
manager/decrypted-report.txt
echo $?

openssl dgst -sha256 \
-verify manager/public.pem \
-signature shared/incident-report.sig \
manager/decrypted-report.txt
echo $?
```

The first verification succeeded; the second failed. The signature uses the default RSA signature padding (Public-Key Cryptography Standards #1 version 1.5, PKCS#1 v1.5), not OAEP encryption padding.

## 6. Tampering detection and original evidence verification

```bash
cp -i manager/decrypted-report.txt manager/tampered-report.txt
ls -l manager/decrypted-report.txt manager/tampered-report.txt
openssl dgst -sha256 manager/decrypted-report.txt manager/tampered-report.txt
openssl dgst -sha256 \
-verify analyst/public.pem \
-signature shared/incident-report.sig \
manager/tampered-report.txt
echo $?

# Change only IR-001 to IR-002 in the experimental copy; save and exit.
nano manager/tampered-report.txt
wc -c manager/decrypted-report.txt manager/tampered-report.txt
openssl dgst -sha256 manager/decrypted-report.txt manager/tampered-report.txt
openssl dgst -sha256 \
-verify analyst/public.pem \
-signature shared/incident-report.sig \
manager/tampered-report.txt
echo $?
diff -u manager/decrypted-report.txt manager/tampered-report.txt
openssl dgst -sha256 analyst/incident-report.txt | diff - evidence/incident-report.sha256
echo $?
openssl dgst -sha256 \
-verify analyst/public.pem \
-signature shared/incident-report.sig \
manager/decrypted-report.txt
echo $?
cmp -s analyst/incident-report.txt manager/decrypted-report.txt
echo $?
```

## 7. Certificate Signing Request (CSR)

```bash
openssl req -new \
-key analyst/private.pem -sha256 \
-out certificates/analyst.csr
openssl req -in certificates/analyst.csr -noout -subject
openssl req -in certificates/analyst.csr -noout -verify
echo $?
openssl req \
-in certificates/analyst.csr -pubkey -noout \
-out certificates/analyst-csr-public.pem
cmp -s analyst/public.pem certificates/analyst-csr-public.pem
echo $?
openssl req -in certificates/analyst.csr -noout -text
```

Request subject: C=US, ST=North Carolina, L=Fayetteville, O=Cybersecurity Lab, OU=Security Operations, CN=analyst.lab.example, emailAddress=analyst@lab.example. No challenge password. This fictional lab identity is not independently validated.

## 8. Root Certificate Authority (CA) initialization

```bash
mkdir -p ca/private ca/certs ca/newcerts ca/crl
ls -ld ca/ ca/private/ ca/certs/ ca/newcerts/ ca/crl/
openssl genpkey \
-algorithm RSA -aes-256-cbc \
-pkeyopt rsa_keygen_bits:4096 \
-out ca/private/root-ca.key.pem
openssl pkey -in ca/private/root-ca.key.pem -check -noout

openssl req -new -x509 \
-key ca/private/root-ca.key.pem \
-sha256 -days 3650 \
-out ca/certs/root-ca.cert.pem \
-subj "/C=US/O=Cybersecurity Lab/CN=Lab Root CA" \
-addext "basicConstraints=critical,CA:TRUE" \
-addext "keyUsage=critical,keyCertSign,cRLSign"
openssl x509 \
-in ca/certs/root-ca.cert.pem \
-noout -subject -issuer -dates \
-ext basicConstraints,keyUsage
```

Advanced Encryption Standard 256-bit (AES-256) in Cipher Block Chaining (CBC) mode protects the root key file. Keep the passphrase separate. Do not install this lab authority in system trust stores.

## 9. Certificate issuance configuration

Initialize once only, before any certificate issuance:

```bash
touch ca/index.txt
echo 1000 > ca/serial
echo 1000 > ca/crlnumber
nano ca/openssl.cnf
```

Final corrected configuration:

```ini
[ ca ]
default_ca = CA_default

[ CA_default ]
dir = ./ca
database = $dir/index.txt
new_certs_dir = $dir/newcerts
certificate = $dir/certs/root-ca.cert.pem
private_key = $dir/private/root-ca.key.pem
serial = $dir/serial
crlnumber = $dir/crlnumber
default_md = sha256
default_days = 365
default_crl_days = 30
policy = policy_lab
x509_extensions = analyst_cert

[ policy_lab ]
countryName = optional
stateOrProvinceName = optional
localityName = optional
organizationName = optional
organizationalUnitName = optional
commonName = supplied
emailAddress = optional

[ analyst_cert ]
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
```

```bash
openssl ca \
-config ca/openssl.cnf \
-in certificates/analyst.csr \
-out certificates/analyst.cert.pem \
-notext
# Approve the two prompts in the controlled lab.
openssl verify \
-CAfile ca/certs/root-ca.cert.pem \
certificates/analyst.cert.pem
openssl verify certificates/analyst.cert.pem
```

Issuance is recorded in the text database. Verification succeeds using the explicit lab root and fails under the default trust configuration.

## 10. Revocation control

```bash
cat ca/index.txt
openssl ca \
-config ca/openssl.cnf \
-revoke certificates/analyst.cert.pem \
-crl_reason keyCompromise
cat ca/index.txt
openssl ca \
-config ca/openssl.cnf -gencrl \
-out ca/crl/root-ca.crl.pem
openssl crl -in ca/crl/root-ca.crl.pem -noout -text

# Revoked certificate is accepted if revocation is not checked.
openssl verify \
-CAfile ca/certs/root-ca.cert.pem \
certificates/analyst.cert.pem

# Enforce the Certificate Revocation List (CRL).
openssl verify \
-CAfile ca/certs/root-ca.cert.pem \
-CRLfile ca/crl/root-ca.crl.pem \
-crl_check certificates/analyst.cert.pem
echo $?
```

Database status changed V → R; the signed CRL recorded serial 1000 (hexadecimal) and Key Compromise as the simulated reason. Final verification returned error 23 and exit status 2 when revocation checking was enabled.
