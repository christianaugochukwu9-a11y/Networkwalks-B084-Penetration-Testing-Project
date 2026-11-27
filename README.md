# Networkwalks-B084-Penetration-Testing-Project
# 🏥 Alderbrook General Hospital — Black-Box Penetration Test

**Networkwalks Cyber Security Training Programme — Batch B084**

[![Status](https://img.shields.io/badge/engagement-completed-success)]()
[![Type](https://img.shields.io/badge/type-black--box%20pentest-blue)]()
[![Scope](https://img.shields.io/badge/scope-authorized%20training%20lab-orange)]()

> ⚠️ **Disclaimer:** This was a fully authorized, time-boxed penetration test performed against a dedicated training target as part of the Networkwalks Batch B084 programme. All testing was conducted under written permission, strictly within the agreed rules of engagement. **These techniques must never be applied to any system without explicit written authorization from the system owner.** The client/hospital name, domain, and all personally identifiable information (staff names, salaries, national ID numbers, shareholder identities, patient names) have been anonymized or redacted in this public version, with approval from the Networkwalks instructor panel.

---

## 📋 Engagement Overview

| | |
|---|---|
| **Client** | Alderbrook General Hospital *(anonymized training target)* |
| **Type** | Full black-box penetration test & vulnerability assessment |
| **Target** | `https://www.alderbrookhospital.example` *(anonymized)* |
| **Duration** | 5 days |
| **Authorization** | Written, on file with Networkwalks |
| **Milestones** | Initial access → Data extraction → Critical exposure discovery → Reporting |

## 🎯 Objective

Determine whether an external, unauthenticated attacker could compromise the confidentiality of patient health records and internal corporate data through weaknesses reachable from the open internet — without social engineering or denial-of-service techniques.

## 🛠️ Tools Used

- **curl** — reconnaissance, authentication testing, SQL injection probing, session handling, file retrieval
- **grep / sed** — response parsing and targeted data extraction
- **qpdf** — PDF encryption inspection and decryption
- **John the Ripper** (`--format=pdf`) — offline password recovery
- **exiftool** — document metadata extraction
- **ffuf** — supplementary content discovery

## 🔍 Methodology

Testing followed a black-box methodology aligned with **PTES** and the **OWASP Web Security Testing Guide (WSTG)**:

1. Passive & active reconnaissance (crawling, `robots.txt`, directory enumeration)
2. Authentication mechanism analysis & input-handling testing
3. Exploitation and authenticated session retrieval
4. Offline password/cryptographic analysis
5. Post-exploitation data analysis
6. Reporting & remediation planning

## 🚨 Key Findings

| ID | Finding | Severity | CVSS v3.1 |
|---|---|---|---|
| F-01 | Public exposure of full database backup via unprotected `/old/` directory | 🔴 Critical | 9.1 |
| F-02 | SQL injection in patient portal login — full authentication bypass | 🔴 Critical | 9.8 |
| F-03 | Verbose SQL error messages disclosed to unauthenticated users | 🟡 Medium | 5.3 |
| F-04 | Weak, dictionary-crackable passwords on confidential PDF lab reports | 🟠 High | 7.5 |
| F-05 | Exposure of staff payroll and shareholder equity data | 🔴 Critical | 9.1 |

### Attack Chain Summary

```
robots.txt disclosed /old/  ──▶  Unauthenticated backup download (.sql)
                                          │
Patient login SQLi (admin'-- -) ──▶  Session established  ──▶  3 PDF reports downloaded
                                          │
                        Offline dictionary attack (John + rockyou.txt)
                                          │
                        All 3 PDFs decrypted in < 10 seconds combined
                                          │
          SQL backup analysis  ──▶  Full staff payroll + shareholder cap table recovered
```

No single weakness was catastrophic on its own — it was the **chain** of an exposed legacy directory, an unsanitized login form, and weak PDF passwords that converted a routine hospital website into a full breach of patient confidentiality and corporate data.

## ✅ Remediation Highlights

- Remove all backup/legacy files from the web root; never rely on `robots.txt` as access control
- Replace raw SQL string concatenation with parameterized queries / prepared statements
- Disable verbose error output in production
- Enforce strong, per-recipient passwords on all encrypted deliverables
- Apply least-privilege access to sensitive database tables; encrypt sensitive columns at rest

## 📄 Full Report

The complete 22-page report — including CVSS vectors, a risk matrix, step-by-step reproduction for every finding, and a full remediation plan — is available in `/report` in this repository.

*(All personally identifiable data — real salary figures, national ID numbers, shareholder and staff identities, patient names — has been redacted or anonymized throughout this public version. This sanitized version was reviewed and approved for publication by the Networkwalks instructor panel.)*

## 🎓 Skills Demonstrated

`Web Application Security` · `SQL Injection` · `Authentication Bypass` · `Password Cracking` · `OSINT/Recon` · `PDF Forensics` · `Technical Report Writing` · `CVSS Scoring` · `OWASP WSTG / PTES Methodology`

---

**Author:** Christiana Joseph Ugochukwu — Networkwalks Batch B084
**License:** This write-up is provided for educational purposes only.
