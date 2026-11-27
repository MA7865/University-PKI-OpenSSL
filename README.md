# PKI Implementation Using OpenSSL

**Course:** CS-353 – Information Security  
**Assignment:** PKI Implementation using OpenSSL  
**Platform:** Windows PowerShell  
**Tool:** OpenSSL

## 1. Project Overview

This project demonstrates the implementation of a basic Public Key Infrastructure (PKI) using OpenSSL.

A University Root Certificate Authority (CA) is established to issue and sign a digital certificate for the University's Examination Department.

The practical explores RSA key generation, certificate creation, Certificate Signing Requests (CSRs), certificate verification, digital signatures, document integrity, and public-key matching.

## 2. Objectives

- Generate RSA public and private key pairs.
- Establish a University Root Certificate Authority.
- Create a self-signed Root CA certificate.
- Generate a Certificate Signing Request (CSR).
- Issue and sign an X.509 certificate.
- Verify certificates using trusted and untrusted CAs.
- Create and verify digital signatures using SHA-256.
- Demonstrate document integrity through signature verification.
- Inspect certificate validity and compare public-key fingerprints.

## 3. Technologies and Concepts

| Technology | Purpose |
|---|---|
| OpenSSL | Cryptographic operations and certificate management |
| RSA | Asymmetric encryption and digital signatures |
| AES-256-CBC | Encryption of the Root CA private key |
| SHA-256 | Cryptographic hashing |
| X.509 | Digital certificate standard |
| PKI | Public Key Infrastructure |

## 4. Project Structure

```text
PKI-Implementation-OpenSSL/
│
├── README.md
├── .gitignore
├── exam_extensions.cnf
├── exam_notice.txt
│
├── exam_public.key
├── exam_request.csr
├── exam_certificate.crt
├── university_ca.crt
├── fake_ca.crt
│
└── screenshots/
    ├── task1_rsa_keys.png
    ├── task2_root_ca.png
    ├── task3_csr.png
    ├── task4_certificate.png
    ├── task5_verification.png
    ├── task6_signature.png
    └── task7_validity_matching.png
```

Private keys and sensitive files are excluded from the repository using `.gitignore`.

## 5. Implementation and OpenSSL Commands

### Task 1 – RSA Key Generation

Generate a 2048-bit RSA private key for the Examination Department.

```powershell
openssl genpkey -algorithm RSA -out exam_private.key -pkeyopt rsa_keygen_bits:2048
```

Extract the corresponding public key:

```powershell
openssl pkey -in exam_private.key -pubout -out exam_public.key
```

Inspect the public key:

```powershell
openssl pkey -pubin -in exam_public.key -text -noout
```

**Explanation:**
- `genpkey` generates a private key.
- `-algorithm RSA` specifies RSA.
- `rsa_keygen_bits:2048` sets the key size.
- `-pubout` extracts the corresponding public key.
- `-text -noout` displays key information without outputting PEM data.

### Task 2 – University Root Certificate Authority

Generate a 4096-bit RSA private key protected using AES-256-CBC.

```powershell
openssl genpkey -algorithm RSA -aes-256-cbc -out university_ca.key -pkeyopt rsa_keygen_bits:4096
```

Create a self-signed Root CA certificate:

```powershell
openssl req -x509 -new -key university_ca.key -sha256 -days 3650 -out university_ca.crt
```

**Explanation:**
- `-aes-256-cbc` encrypts the private key.
- `-x509` creates a self-signed X.509 certificate.
- `-sha256` specifies the hashing algorithm.
- `-days 3650` sets the certificate validity period.
- `-key` specifies the Root CA private key.

The Root CA certificate establishes the trust anchor for the PKI.

### Task 3 – Certificate Signing Request (CSR)

Generate a CSR using the Examination Department's private key.

```powershell
openssl req -new -key exam_private.key -out exam_request.csr
```

Inspect the CSR:

```powershell
openssl req -in exam_request.csr -text -noout
```

**Explanation:**

A CSR contains the applicant's identifying information and public key. It is submitted to the Certificate Authority for certificate issuance.

### Task 4 – Certificate Issuance

Use the University Root CA to sign the Examination Department's CSR.

```powershell
openssl x509 -req -in exam_request.csr -CA university_ca.crt -CAkey university_ca.key -CAcreateserial -out exam_certificate.crt -days 365 -sha256 -extfile exam_extensions.cnf -extensions <extension_section>
```

Replace `<extension_section>` with the actual extension section name defined in `exam_extensions.cnf`.

Inspect the issued certificate:

```powershell
openssl x509 -in exam_certificate.crt -text -noout
```

The certificate extensions define the permitted uses of the certificate, including its role as an end-entity certificate rather than a CA certificate.

### Task 5 – Certificate Verification

Verify the Examination Department certificate using the trusted University Root CA:

```powershell
openssl verify -CAfile university_ca.crt exam_certificate.crt
```

**Expected output:**

```text
exam_certificate.crt: OK
```

Verify using an unrelated Fake CA certificate:

```powershell
openssl verify -CAfile fake_ca.crt exam_certificate.crt
```

**Expected result:** Verification failure because the certificate was not issued by the Fake CA.

### Task 6 – Digital Signature and Document Integrity

Create a digital signature for the examination notice:

```powershell
openssl dgst -sha256 -sign exam_private.key -out exam_signature.bin exam_notice.txt
```

Verify the signature using the Examination Department's public key:

```powershell
openssl dgst -sha256 -verify exam_public.key -signature exam_signature.bin exam_notice.txt
```

**Expected output:**

```text
Verified OK
```

Modify the contents of `exam_notice.txt` and run the verification command again.

**Expected output:**

```text
Verification failure
```

This demonstrates that even a small modification to a signed document causes signature verification to fail.

### Task 7 – Certificate Validity and Public-Key Matching

Inspect the certificate's validity dates:

```powershell
openssl x509 -in exam_certificate.crt -noout -dates
```

Extract the public key from the issued certificate:

```powershell
openssl x509 -in exam_certificate.crt -pubkey -noout -out extracted_public.key
```

Convert the original and extracted public keys into DER format:

```powershell
openssl pkey -pubin -in exam_public.key -outform DER -out original_public.der

openssl pkey -pubin -in extracted_public.key -outform DER -out extracted_public.der
```

Calculate SHA-256 fingerprints:

```powershell
openssl dgst -sha256 original_public.der

openssl dgst -sha256 extracted_public.der
```

**Expected result:** Both SHA-256 hashes should match, demonstrating that the public key in the issued certificate corresponds to the original Examination Department public key.

## 6. Expected Results

| Experiment | Expected Result |
|---|---|
| RSA key generation | Private and public keys generated |
| Root CA creation | Self-signed CA certificate generated |
| CSR generation | CSR successfully created |
| Certificate issuance | Examination Department certificate issued |
| Trusted CA verification | Successful (`OK`) |
| Fake CA verification | Failed |
| Original document signature | `Verified OK` |
| Modified document signature | `Verification failure` |
| Public-key fingerprint comparison | Matching SHA-256 hashes |

## 7. Security Considerations

- Private keys must remain confidential.
- The University Root CA private key is protected using AES-256-CBC.
- Private keys and passphrases must never be committed to a public repository.
- Public certificates, CSRs, and public keys can generally be shared.
- Certificate verification establishes trust in the issuing CA, but additional checks may be required in real-world deployments, such as hostname validation and certificate revocation checking.

## 8. Conclusion

This project demonstrates the fundamental workflow of Public Key Infrastructure using OpenSSL. It covers RSA key generation, Root CA establishment, certificate issuance, certificate verification, digital signatures, document integrity, and public-key matching.

The experiments illustrate how PKI establishes trust between entities and how cryptographic mechanisms support authentication, integrity, and secure communication.

## 9. References

- [OpenSSL Documentation](https://docs.openssl.org/)
- [RFC 5280 – Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://datatracker.ietf.org/doc/html/rfc5280)
- [RFC 8017 – PKCS #1: RSA Cryptography Specifications](https://datatracker.ietf.org/doc/html/rfc8017)