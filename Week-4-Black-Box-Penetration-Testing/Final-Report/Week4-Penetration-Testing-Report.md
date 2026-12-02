# Week 4: Black-Box Penetration Testing Report

## 1. Executive Summary

This report presents the findings from the Week 4 Black-Box Penetration Testing lab conducted against the Mediroza Hospital website.

The assessment involved examining the hospital website, reviewing patient portal access, analyzing PDF documents, checking file metadata and investigating a database backup discovered during the lab.

The investigation identified exposure of confidential hospital information, including employee salary records and shareholder details.

**Overall Risk Rating: High**

The findings show that sensitive information may be exposed when files and backups are not properly secured.

## 2. Scope and Methodology

### Scope

The assessment focused on the Mediroza Hospital website and the files made available within the authorized educational lab environment.

The main objectives were:

- Examine the website and patient portal.
- Identify information that could be accessed through the website.
- Download and analyze PDF documents provided in the lab.
- Review PDF metadata for additional information.
- Investigate the database backup clue.
- Identify confidential employee and shareholder information.

### Tools Used

- Kali Linux
- Mozilla Firefox
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- QPDF
- ExifTool
- Linux terminal

### Methodology

I followed a black-box testing approach. I started by examining the website and patient portal without relying on internal system documentation.

I then reviewed the available PDF files, checked their properties and metadata, and investigated the additional information identified during the analysis.

All activities were performed within the authorized educational lab environment.

## 3. Findings and Proof of Exploitation

### M1: Initial Access and Website Reconnaissance

I started by visiting the Mediroza Hospital website and examining the available pages.

I also opened the patient portal and reviewed the login page.

During reconnaissance, I observed a SQL-related warning while examining the website.

**Evidence:**
- M1_STEP1_Patient-Portal.png
- M1_STEP2_Patient-Login-Page.png
- M1_STEP3_SQL-Query-Warning.png

### M2: PDF Analysis

During this milestone, I downloaded and examined the PDF reports available in the lab environment.

I used Networkwalks tools to examine password-related information and the hash output. I also used QPDF to test PDF password verification and ExifTool to inspect document metadata.

One PDF contained an internal comment referring to a database backup stored in the `/old` directory.

This metadata provided an important clue for further investigation.

**Evidence:**
- M2_STEP1_Patient-PDF-Download.png
- M2_STEP2_Networkwalks-Password-Cracker.png
- M2_STEP3_Hash-Calculator-Result.png
- M2_STEP4_QPDF-Password-Verification.png
- M2_STEP5_PDF-Metadata.png

### M3: Critical Data Exposure

During this milestone, I examined the database backup available in the authorized lab environment

## 4. Risk Rating

The overall risk level for this assessment is **High** because confidential hospital information was found in the database backup.

| Finding | Risk Level | Reason |
|---|---|---|
| SQL-related warning | Medium | Further testing is needed to confirm whether it indicates a vulnerability. |
| PDF metadata exposure | Medium | Internal information was visible in document properties. |
| Database backup exposure | High | Confidential employee salary and shareholder information was exposed. |

### Overall Risk: High

The database backup exposure is the most serious finding because it contained confidential employee and shareholder records.

## 5. Recommendations and Remediation

The following security improvements are recommended:

1. Remove database backups from publicly accessible directories.
2. Store backup files in secure locations with restricted access.
3. Use strong authentication and access controls.
4. Encrypt database backups to protect confidential information.
5. Validate and sanitize website input to reduce SQL injection risks.
6. Remove sensitive information from PDF metadata before sharing documents.
7. Regularly review server permissions and access logs.
8. Investigate whether confidential information was accessed by unauthorized users.

## Conclusion

This assessment helped me understand how website reconnaissance, PDF analysis and metadata inspection can reveal important security issues.

The most serious finding was the exposure of confidential employee salary and shareholder information in a database backup.

All testing was performed within the authorized educational lab environment.
