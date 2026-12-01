# 🏥 WEEK 4: BLACK-BOX PENETRATION TESTING
## MEDIROZA GENERAL HOSPITAL

**Cybersecurity Practical | Network Security | Week 4 Lab**

---

## 📋 Assessment Details

| Field | Details |
|---|---|
| Project | Week 4 Black-Box Penetration Testing |
| Target Website | `https://medirozahospital.com` |
| Operating System | Kali Linux |
| Testing Environment | Educational Lab |
| Assessment Type | Black-Box Web Application Security Testing |
| Tools | Firefox, cURL, QPDF, ExifTool, Hash Calculator, Password Cracker |
| Status | Practical activities completed; evidence documentation in progress |

> **Note:** This project documents activities performed in an authorized educational lab environment.

---

# 1. Executive Summary

This project documents a Week 4 black-box penetration testing practical conducted against the Mediroza General Hospital lab website.

The exercise focused on exploring the hospital's web application, accessing the patient portal within the lab environment, retrieving PDF documents, examining PDF password protection, and extracting document metadata using security tools available in Kali Linux.

The practical involved three main areas:

1. **Initial Access and Website Reconnaissance:** Navigating the target website, examining its publicly available `robots.txt` file, and accessing the patient portal as instructed in the lab.
2. **PDF Security Analysis:** Downloading PDF reports, installing QPDF, and attempting to process password-protected PDF documents.
3. **Metadata Investigation:** Using ExifTool to inspect PDF properties and identify potentially sensitive information embedded in document metadata.

One notable observation was an internal operational comment discovered in the metadata of one PDF file. The comment referred to a database backup being moved to an `/old` directory before a website migration.

The exercise demonstrated the importance of secure document handling, metadata sanitization, and proper access controls.

---

# 2. Scope and Rules of Engagement

### Target

`https://medirozahospital.com`

### Scope of Activities

- Website navigation and initial reconnaissance.
- Inspection of the website's `robots.txt` file.
- Patient portal activity within the educational lab.
- Retrieval of lab PDF documents.
- PDF password-protection analysis.
- PDF metadata extraction and inspection.

### Rules

- Testing must remain within the authorized lab environment.
- No testing of unrelated systems.
- No denial-of-service activity.
- No social engineering.
- No publication of passwords, patient information, or confidential records.

---

# 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing operating system |
| Firefox | Website navigation and portal access |
| cURL | Retrieving website information |
| QPDF | PDF password-protection analysis |
| ExifTool | Extracting PDF metadata |
| Hash Calculator | Generating or examining file hashes |
| Password Cracker | Testing PDF password strength |

---

# 4. Methodology and Project Milestones

The practical was divided into three main milestones.

## MILESTONE 1: INITIAL ACCESS AND RECONNAISSANCE

The first milestone involved opening Kali Linux, launching Firefox, and navigating to the Mediroza Hospital website.

The patient portal was accessed using the credentials available within the lab environment. PDF documents were then retrieved for further examination.

The following command was also used to inspect the website's `robots.txt` file:

```bash
curl https://medirozahospital.com/robots.txt
```

The output identified the following restricted crawler paths:

```text
/patient/
/staff/
/old/
```

The file also referenced the website sitemap.

**Observation:** The `robots.txt` file disclosed several directory names. This does not independently establish that those directories are publicly accessible.

## MILESTONE 2: PDF PASSWORD-PROTECTION ANALYSIS

The second milestone focused on examining the downloaded PDF files.

QPDF was initially unavailable in Kali Linux. Package dependency issues were resolved before installation.

Commands used included:

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
sudo apt install qpdf
```

QPDF installation was verified using:

```bash
qpdf --version
```

**Version confirmed:** QPDF 12.4.2

The downloaded files were located in the Downloads directory:

```bash
cd ~/Downloads
ls
```

PDF processing commands were then attempted against the three source documents using lab test passwords.

The results will be documented alongside the Hash Calculator and Password Cracker evidence.

## MILESTONE 3: PDF METADATA INVESTIGATION

ExifTool was used to inspect the metadata of the three generated PDF files.

Commands executed:

```bash
exiftool report1.pdf
exiftool report2.pdf
exiftool report3.pdf
```

The analysis extracted document properties including:

- PDF version
- File size
- Author
- Creator
- Producer
- Subject
- Title
- Page count
- Comments and other metadata fields

A notable observation was identified in the metadata of `report3.pdf`.

The comment referred to a database backup being moved to the `/old` directory before a site migration.

**Security observation:** Internal operational information embedded in document metadata may provide useful reconnaissance information to an attacker.

---

# 5. Findings and Proof of Evidence

## FINDING 01: Directory Information Disclosure Through robots.txt

**Severity:** Informational

**Location:** `https://medirozahospital.com/robots.txt`

**Description:**

The website's `robots.txt` file contained references to the following directories:

- `/patient/`
- `/staff/`
- `/old/`

This information reveals directory naming conventions used by the website.

**Impact:**

An attacker may use publicly available directory names to guide further reconnaissance. However, the presence of these entries alone does not demonstrate unauthorized access.

**Recommendation:**

Sensitive directories should be protected using proper authentication and authorization controls. The `robots.txt` file should never be used as a security mechanism.

## FINDING 02: Internal Operational Information in PDF Metadata

**Severity:** Low to Medium (context-dependent)

**Location:** `report3.pdf`

**Description:**

ExifTool identified an internal comment in the PDF metadata referring to a database backup being moved to the `/old` directory before a website migration.

**Evidence:**

```text
Author: j.malik
Creator: Mediroza CMS 1.4.2
Comments: DB backup moved to /old before site migration, do not delete
```

**Impact:**

Metadata containing internal comments, file paths, or operational information may reveal details about an organization's infrastructure and document-generation processes.

**Recommendation:**

Organizations should sanitize document metadata before distributing PDF files. Internal comments, migration notes, usernames, and unnecessary operational information should be removed.

## FINDING 03: PDF Password-Protection Testing

**Severity:** Pending verification

**Description:**

QPDF commands were attempted against three downloaded PDF documents using test passwords supplied during the lab.

The available terminal evidence confirms that the commands were executed, but additional verification is required before claiming that all documents were successfully decrypted.

**Recommendation:**

Organizations should use strong, unique document passwords and secure document-delivery mechanisms. Sensitive documents should also be protected through appropriate access-control systems.

---

# 6. Risk Assessment Summary

| Finding | Severity |
|---|---|
| Directory information in robots.txt | Informational |
| Internal operational information in PDF metadata | Low–Medium |
| PDF password-protection testing | Pending verification |
| Patient portal access | Pending evidence review |

---

# 7. Recommendations and Remediation

1. **Secure Sensitive Directories:** Apply server-side authentication and authorization to all restricted resources.
2. **Sanitize PDF Metadata:** Remove internal comments, usernames, and operational information before distributing documents.
3. **Improve PDF Protection:** Use strong, unique passwords and secure document-sharing mechanisms.
4. **Protect Patient Information:** Ensure that patient records are accessible only to authorized users.
5. **Secure Backup Files:** Keep database backups outside publicly accessible web directories.
6. **Review Web Configuration:** Disable unnecessary directory indexing and avoid exposing internal operational details.

---

# 8. Conclusion

The Week 4 practical provided hands-on experience with black-box security testing using Kali Linux.

The exercise covered website reconnaissance, patient portal interaction, PDF password-protection analysis, and metadata investigation.

The most notable observation was the discovery of internal operational information within a PDF document's metadata.

This practical highlighted the importance of document sanitization, secure file handling, proper access controls, and careful management of sensitive organizational information.

---

# 9. Author

**Name:** Aditi Pashte  
**Program:** Network Security / Cybersecurity  
**Practical:** Week 4 Black-Box Penetration Testing  
**GitHub:** https://github.com/pashteaditi27-del/My-Cybersecurity-Lab/

---

## Disclaimer

This repository is intended solely for educational purposes and authorized cybersecurity lab activities. All testing should be conducted within the permitted scope. No unauthorized access or misuse of systems or information is intended.
