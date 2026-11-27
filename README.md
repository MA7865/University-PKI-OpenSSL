# PKI Implementation Using OpenSSL

**Course:** CS-353 – Information Security  
**Assignment:** Assignment 02 – PKI Implementation using OpenSSL  
**Platform:** Windows PowerShell  
**Tool:** OpenSSL 1.1.1 or later

## Project Overview

This project demonstrates the implementation of a basic Public Key Infrastructure (PKI) using OpenSSL.

A University Root Certificate Authority (CA) is established to issue and sign a digital certificate for the University's Examination Department. The project explores RSA key generation, certificate creation, Certificate Signing Requests (CSRs), certificate verification, and digital signatures.

## Objectives

- Generate a 2048-bit RSA key pair for the Examination Department.
- Create a 4096-bit encrypted RSA private key for the University Root CA.
- Generate a self-signed Root CA certificate.
- Create a Certificate Signing Request (CSR).
- Issue and sign an X.509 certificate using the University CA.
- Verify certificates using trusted and untrusted Certificate Authorities.
- Generate and verify digital signatures using SHA-256 and RSA.
- Demonstrate document integrity by modifying a digitally signed document.
- Inspect certificate validity dates and verify public-key matching.

## Technologies Used

- OpenSSL
- RSA asymmetric cryptography
- AES-256-CBC encryption
- SHA-256 hashing
- X.509 digital certificates
- Windows PowerShell

## Project Structure

```text
University_PKI/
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
```

*Note: Private keys and other sensitive or generated files are excluded from the public repository using `.gitignore`.*

## Implementation Tasks

### Task 1 – RSA Key Generation
Generated a 2048-bit RSA private key and extracted its corresponding public key for the Examination Department.

### Task 2 – University Root CA
Generated a 4096-bit RSA private key protected using AES-256-CBC and created a self-signed Root CA certificate.

### Task 3 – Certificate Signing Request
Generated a CSR containing the Examination Department's identity and public key.

### Task 4 – Certificate Issuance
Created certificate extensions and used the University Root CA to sign the CSR, producing an X.509 certificate.

### Task 5 – Certificate Verification
Verified the Examination Department certificate using the trusted University Root CA. Also tested verification using an unrelated Fake CA to demonstrate certificate trust validation.

### Task 6 – Digital Signature
Created a digital signature for an examination notice using the Examination Department's private key and SHA-256. Verified the original document and tested verification after modifying its contents.

### Task 7 – Certificate Validity and Public-Key Matching
Inspected certificate validity dates and compared SHA-256 fingerprints of the public key extracted from the certificate and the original public key.

## Expected Results

| Experiment | Expected Result |
|---|---|
| Verification using University Root CA | Successful |
| Verification using Fake CA | Failed |
| Original document signature verification | Verified OK |
| Modified document signature verification | Verification failure |
| Public-key fingerprint comparison | Matching hashes |

## How to Run

1. Install OpenSSL (version 1.1.1 or later).
2. Open Windows PowerShell.
3. Navigate to the project directory.
4. Execute the OpenSSL commands in the order described in the practical guide.
5. Enter the CA private-key passphrase whenever prompted.
6. Observe the outputs and verify the expected results.

Refer to the accompanying practical documentation for detailed commands, explanations, and expected outputs.

## Security Considerations

- Private keys must remain confidential.
- The University CA private key is encrypted using AES-256-CBC.
- Private keys and passphrases must never be committed to a public repository.
- The Fake CA private key generated during the experiment is unencrypted and must also be protected.
- Public certificates and public keys may be shared.

## Conclusion

This project demonstrates the fundamental PKI workflow using OpenSSL, including RSA key generation, CA establishment, certificate issuance, certificate-chain verification, digital signatures, document integrity verification, and public-key matching.