# University PKI Implementation using OpenSSL

## CS-353: Information Security – Assignment 02

**Project:** Public Key Infrastructure (PKI) Implementation using OpenSSL  
**Institution:** National University of Sciences and Technology (NUST)  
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
