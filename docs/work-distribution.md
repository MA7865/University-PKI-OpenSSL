

# **2. Task division among five members**

The division below follows the actual dependency order of the PKI workflow.

## **Team responsibility overview**

**Member 1 – CA Administrator**

Task 2

University Root CA creation, private key protection, self-signed certificate.

**Member 2 – Examination Department**

Tasks 1 & 3

RSA key generation, public key extraction, CSR generation.

**Member 3 – Certificate Issuance**

Task 4

CA signing process, X.509 certificate generation, certificate extensions.

**Member 4 – Certificate Verification**

Tasks 5 & 7

Trusted/untrusted CA verification, certificate validity, public-key matching.

**Member 5 – Digital Signatures**

Task 6

Document signing, signature verification, tampering experiment.

## **Detailed responsibilities**

### **Member 1 – University Root CA Administrator**

**Assigned tasks:** Task 2

Responsibilities:

1. Generate the University CA's 4096-bit RSA private key.
2. Protect the CA private key using AES-256 encryption and a passphrase.
3. Create the self-signed University Root CA certificate.
4. Configure the CA identity:
   - Country: PK
   - State: ICT
   - Location: Islamabad
   - Organization: University
   - Organizational Unit: IT Department
   - Common Name: University Root CA
5. Configure CA extensions:
   - `CA:TRUE`
   - `keyCertSign`
   - `cRLSign`
6. Inspect the generated CA certificate.
7. Provide screenshots of successful execution and certificate details.

**Files owned:**

```
university_ca.key
university_ca.crt
```

**Viva preparation:**

- What is a Certificate Authority?
- What is a Root CA?
- Why is the CA private key encrypted?
- Why is the CA key 4096 bits?
- What is a self-signed certificate?
- What is the purpose of CA:TRUE?
- What is the difference between a CA certificate and an end-entity certificate?

### **Member 2 – Examination Department Key Management**

**Assigned tasks:** Tasks 1 and 3

Responsibilities:

1. Create the working directory.
2. Generate the Examination Department's 2048-bit RSA private key.
3. Extract its corresponding public key.
4. Display and inspect the public key.
5. Generate a CSR using the private key.
6. Include the correct organizational details in the CSR.
7. Inspect the CSR and identify its subject and public-key information.

**Files owned:**

```
exam_private.key
exam_public.key
exam_request.csr
```

**Viva preparation:**

- What is asymmetric encryption?
- What is the difference between a public and private key?
- What is RSA?
- Why do we use 2048-bit RSA?
- What is a CSR?
- What information does a CSR contain?
- Does a CSR contain the private key?
- Why does the Examination Department generate its own key pair instead of receiving one from the CA?

### **Member 3 – Certificate Issuance and Signing**

**Assigned task:** Task 4

Responsibilities:

1. Receive the CSR from Member 2.
2. Inspect the CSR before signing.
3. Create `exam_extensions.cnf`.
4. Configure certificate extensions:
   - `CA:FALSE`
   - `digitalSignature`
   - `clientAuth`
   - Subject Key Identifier
   - Authority Key Identifier
5. Use the University CA certificate and private key to sign the CSR.
6. Generate the Examination Department's X.509 certificate.
7. Inspect the generated certificate.
8. Identify and document:
   - Issuer
   - Subject
   - Validity period
   - Signature algorithm
   - Certificate extensions

**Files owned:**

```
exam_extensions.cnf
exam_certificate.crt
```

**Viva preparation:**

- What is an X.509 certificate?
- What is certificate issuance?
- What is certificate signing?
- What is the difference between a CSR and a certificate?
- What is the issuer field?
- What is the subject field?
- What is the purpose of CA:FALSE?
- What are Key Usage and Extended Key Usage?
- Why does the CA sign the certificate?

### **Member 4 – Certificate Verification and Validation**

**Assigned tasks:** Tasks 5 and 7

Responsibilities:

1. Verify the Examination Department's certificate using `university_ca.crt`.
2. Demonstrate successful certificate verification.
3. Generate a separate fake CA.
4. Attempt to verify the Examination Department's certificate using the fake CA.
5. Demonstrate verification failure.
6. Inspect certificate validity dates.
7. Extract the public key from the issued certificate.
8. Compare the SHA-256 fingerprints of:
   - Original Examination Department public key.
   - Public key extracted from the certificate.
9. Confirm whether the fingerprints match.

**Files owned:**

```
fake_ca.key
fake_ca.crt
certificate_public.key
```

**Viva preparation:**

- What is certificate verification?
- What is a trusted CA?
- Why does verification fail with a fake CA?
- What does `openssl verify` do?
- What are `notBefore` and `notAfter`?
- What is a certificate fingerprint?
- Why do the public-key fingerprints match?
- What happens if the certificate has expired?

### **Member 5 – Digital Signature and Document Integrity**

**Assigned task:** Task 6

Responsibilities:

1. Create `exam_notice.txt` with the examination announcement.
2. Generate a digital signature using the Examination Department's private key.
3. Use SHA-256 as the hashing algorithm.
4. Verify the signature using the Examination Department's public key.
5. Record the successful verification output.
6. Modify the examination date from 15 December to 20 December.
7. Attempt verification again using the original signature.
8. Record the failed verification output.
9. Explain how digital signatures provide integrity and authentication.

**Files owned:**

```
exam_notice.txt
exam_signature.bin
```

**Viva preparation:**

- What is a digital signature?
- What is hashing?
- What is SHA-256?
- How does RSA signing work?
- Why is the private key used for signing?
- Why is the public key used for verification?
- What happens if even one character of a signed document changes?
- Does a digital signature provide confidentiality?

# **3. Important: How members will work together**

Do not let all five members independently create their own University PKI environments. That would defeat the purpose of demonstrating a single trusted PKI hierarchy.

Instead, use this workflow:

## **Shared PKI workflow**

1. **Member 1 creates University Root CA**

   Produces `university_ca.key` and `university_ca.crt`.
2. **Member 2 creates Examination Department keys and CSR**

   Produces `exam_private.key`, `exam_public.key`, and `exam_request.csr`.
3. **Member 3 issues the certificate**

   Uses Member 1's CA files and Member 2's CSR to produce `exam_certificate.crt`.
4. **Member 4 verifies the certificate**

   Uses the issued certificate and trusted CA certificate to demonstrate verification.
5. **Member 5 signs the examination notice**

   Uses Member 2's private/public key pair to demonstrate digital signatures.

**Important security rule:** The CA private key and Examination Department private key should not be committed to GitHub. Share private keys only through a secure method when absolutely necessary for the practical work. Do not upload them to a public repository.

For the GitHub repository, use placeholder files such as `.gitkeep` where necessary, and provide instructions for generating the keys locally.

# **4. Recommended folder structure**

I recommend a slightly more organized structure than the assignment's basic directory structure. It will make your GitHub repository easier to navigate and your final report easier to compile.

```
University-PKI-OpenSSL/
│
├── README.md
├── .gitignore
│
├── docs/
│   ├── Assignment_Instructions.pdf
│   ├── PKI_Architecture.md
│   ├── Workflow.md
│   └── Assignment_Report.pdf
│
├── scripts/
│   ├── 01_generate_exam_keys.ps1
│   ├── 02_create_university_ca.ps1
│   ├── 03_generate_csr.ps1
│   ├── 04_issue_certificate.ps1
│   ├── 05_verify_certificate.ps1
│   ├── 06_digital_signature.ps1
│   └── 07_certificate_validation.ps1
│
├── config/
│   └── exam_extensions.cnf
│
├── certificates/
│   ├── university_ca.crt
│   ├── exam_certificate.crt
│   └── fake_ca.crt
│
├── requests/
│   └── exam_request.csr
│
├── public_keys/
│   ├── exam_public.key
│   └── certificate_public.key
│
├── signatures/
│   ├── exam_notice.txt
│   └── exam_signature.bin
│
├── evidence/
│   ├── member_1_ca/
│   ├── member_2_keys_csr/
│   ├── member_3_certificate/
│   ├── member_4_verification/
│   └── member_5_signatures/
│
└── reports/
    └── Assignment_Report.pdf
```

**A note about this structure:**

- `scripts/`: PowerShell scripts containing the commands used for each task.
- `config/`: Configuration files for certificate extensions.
- `certificates/`: Public certificates.
- `requests/`: Certificate Signing Requests.
- `public_keys/`: Public keys only.
- `signatures/`: The sample document and its signature.
- `evidence/`: Screenshots from all five members.
- `docs/`: Architecture and workflow documentation.
- `reports/`: Final submission report.

The original assignment asks for a `University_PKI` working directory and the listed generated files. You can maintain this structure locally during execution and organize the shareable outputs into the GitHub structure above.&#x20;

Pasted text(20261122-085347).txt



# **5. GitHub&#x20;**`.gitignore`

This is particularly important because you are working with cryptographic private keys.

Add the following to `.gitignore`:

```
# Private keys
*.key
*.pem

# Private CA database / serial working files
*.srl
*.db
*.db.attr
*.old

# Temporary files
*.tmp
*.log

# Operating system files
.DS_Store
Thumbs.db

# Python (if needed)
__pycache__/
```

Do not commit:

- `university_ca.key`
- `exam_private.key`
- `fake_ca.key`

Also, do not upload passphrases or private-key backups.

# **6. GitHub collaboration guidelines**

To prevent conflicts, I recommend assigning each member ownership of their respective scripts and evidence folders.

| Member | Script                                                       | Evidence folder          |
| ------ | ------------------------------------------------------------ | ------------------------ |
| M1     | `02_create_university_ca.ps1`                                | `member_1_ca/`           |
| M2     | `01_generate_exam_keys.ps1`, `03_generate_csr.ps1`           | `member_2_keys_csr/`     |
| M3     | `04_issue_certificate.ps1`                                   | `member_3_certificate/`  |
| M4     | `05_verify_certificate.ps1`, `07_certificate_validation.ps1` | `member_4_verification/` |
| M5     | `06_digital_signature.ps1`                                   | `member_5_signatures/`   |

Suggested Git workflow:

```
git clone <repository-url>

git checkout -b member-2-keys-csr

# Make your changes

git add .
git commit -m "Add Examination Department RSA keys and CSR workflow"

git push origin member-2-keys-csr
```

Each member should create their own branch and submit a Pull Request. One person should review and merge changes into `main`.

# **7. Final report division**

The report should not be written entirely by one member at the end.

| Section                           | Responsible member    |
| --------------------------------- | --------------------- |
| Introduction and PKI concepts     | Member 1              |
| University CA implementation      | Member 1              |
| RSA key generation and CSR        | Member 2              |
| Certificate issuance              | Member 3              |
| Certificate verification          | Member 4              |
| Validity and public-key matching  | Member 4              |
| Digital signatures and tampering  | Member 5              |
| Overall architecture and workflow | All members           |
| Conclusion                        | All members           |
| Formatting and final compilation  | One designated editor |

Each member should submit:

- Their explanation of the assigned task.
- Commands executed.
- Relevant screenshots.
- Expected output.
- Actual output.
- Brief explanation of the results.

# **8. Common deliverables checklist**

**Submission tracker**

0/9 completed

**University Root CA** (M1)

CA private key (local only), CA certificate

**Examination Department RSA keys** (M2)

Private key (local only), public key

**Certificate Signing Request** (M2)

exam_request.csr

**Issued X.509 certificate** (M3)

exam_certificate.crt

**Certificate verification** (M4)

Successful and failed verification screenshots

**Validity and public-key matching** (M4)

Dates and matching fingerprints screenshots

**Digital signature** (M5)

exam_notice.txt, exam_signature.bin

**Tampering experiment** (M5)

Successful and failed signature verification screenshots

**Final documentation** (All)

Assignment_Report.pdf

# **9. My recommendations before starting**

There are a few things I would establish as a team before anyone starts implementing:

1. **One common environment:** Everyone should use Windows PowerShell and the same OpenSSL version (1.1.1 or above, as specified).
2. **Consistent filenames:** Do not let members independently rename the generated files. The filenames must match across the workflow.
3. **One CA:** There must be one University Root CA used throughout the project.
4. **Evidence first:** Every member should capture screenshots while executing commands, not recreate the environment later just for screenshots.
5. **Individual viva preparation:** Everyone should understand the entire PKI workflow, not just their assigned task.
6. **Test the integrated workflow:** Before final submission, one person should run through the complete process using the shared public artifacts and locally generated private keys.

One particularly important point: **all five members should be able to explain the difference between certificate verification and digital signature verification.** These are two different operations, and they are both central to this assignment.

## **10. Suggested README introduction**

You can use this as the starting content for your repository's `README.md`:

# University PKI Implementation using OpenSSL

## CS-353: Information Security – Assignment 02

**Project:** Public Key Infrastructure (PKI) Implementation using OpenSSL\
**Institution:** National University of Sciences and Technology (NUST)\
**School:** School of Electrical Engineering and Computer Science (SEECS)

## Overview

This project implements a basic Public Key Infrastructure (PKI) environment for a university using OpenSSL.

The implementation establishes a University Root Certificate Authority (CA), generates RSA key pairs for the Examination Department, creates Certificate Signing Requests (CSRs), issues X.509 digital certificates, and demonstrates certificate verification and digital signatures.

## Project Objectives

- Generate RSA public and private key pairs.
- Establish a University Root Certificate Authority.
- Generate and process Certificate Signing Requests.
- Issue and sign X.509 digital certificates.
- Verify certificate authenticity using a trusted CA.
- Generate and verify digital signatures.
- Demonstrate document integrity through a tampering experiment.
- Inspect certificate validity and public-key matching.

## Technologies

- OpenSSL
- Windows PowerShell
- Git and GitHub

## Team

Five-member group assignment for CS-353: Information Security.

## Repository Structure

- `scripts/` – OpenSSL implementation scripts.
- `config/` – Certificate configuration files.
- `certificates/` – Public digital certificates.
- `requests/` – Certificate Signing Requests.
- `public_keys/` – Public keys.
- `signatures/` – Sample documents and digital signatures.
- `evidence/` – Practical implementation screenshots.
- `docs/` – Architecture and project documentation.
- `reports/` – Final assignment report.

## Security Notice

Private keys and passphrases are excluded from this repository. They must be generated and stored securely in the local working environment.

**Final recommendation:** Use the five-member division above, keep `University-PKI-OpenSSL` as the repository name, and have Member 1 and Member 2 complete their initial work first because the other members depend on their outputs. Members 3, 4, and 5 can prepare their scripts and documentation in parallel while waiting for the required files.