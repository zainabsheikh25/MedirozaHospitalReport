# Mediroza General Hospital — Penetration Test (Networkwalks Internship, Week 4)

Black-box penetration test of a simulated hospital web application, conducted as part of the Networkwalks cybersecurity internship (Batch B084).

> ⚠️ **Scope & disclaimer:** All testing was performed against an intentionally vulnerable training target, with written authorization from Networkwalks, under their defined rules of engagement (no social engineering, no DoS, target-domain only). Patient and staff records shown here are synthetic training data. No techniques in this repo should be used against any system without explicit written permission from its owner.

## Objective

Simulate a real-world black-box engagement end to end: find a way in, retrieve protected data, escalate to a critical data exposure, and document everything in a professional pentest report.

## Milestones

| # | Milestone | Status |
|---|---|---|
| M1 | Initial Access — retrieve 3 confidential patient PDF reports | ✅ |
| M2 | Data Extraction — crack encryption on all 3 files | ✅ |
| M3 | Attack (cracking) — find staff salaries & shareholder details | ✅ |
| M4 | Pentest Report — full write-up for the client | ✅ |

## Summary of Findings

| Finding | Risk | Description |
|---|---|---|
| SQL Injection — Auth Bypass | **Critical** | Patient Portal login (`/patient/login.php`) was vulnerable to classic SQLi (`admin' --`), allowing full authentication bypass with no valid credentials. |
| Weak PDF Passwords | **High** | All 3 retrieved lab reports were encrypted with dictionary-crackable passwords (e.g. `password`, `!@#$%^&`), recovered in seconds. |
| Metadata Disclosure | **Medium** | A decrypted report's embedded metadata contained an internal note referencing a legacy backup path (`/old`). |
| Exposed DB Backup | **Critical** | `/old/` had directory listing enabled, exposing a full SQL backup with staff salaries, national IDs, and the shareholder register. |

## Methodology

1. **Recon** — manual review of page source, robots.txt, form structure, and CMS fingerprinting.
2. **Exploitation (M1)** — manual SQLi testing confirmed via a raw `mysqli_query()` error; `admin' --` bypassed authentication on the Patient Portal.
3. **Extraction (M2)** — hash extraction (`pdf2john`-style) and dictionary attacks recovered all 3 PDF passwords.
4. **Pivot (M3)** — metadata analysis (`exiftool`) on a decrypted file surfaced a reference to a legacy directory, which was found publicly browsable and contained an unprotected database backup.
5. **Reporting (M4)** — findings consolidated into a client-ready report with risk ratings and remediation steps.

## Tools Used

- Burp Suite Community Edition
- sqlmap
- ExifTool
- Browser DevTools
- Networkwalks' hash/password-cracking utilities

## Repository Contents

- `Mediroza_Pentest_Report.docx` — full client-facing penetration testing report (Executive Summary, Methodology, Findings, Risk Ratings, Recommendations)

## Key Takeaway

A single unparameterized SQL query in a login form led, step by step, to full exposure of a hospital's payroll and ownership records — a reminder of how quickly a single input-validation gap can cascade into a critical data breach when combined with weak downstream controls (passwords, metadata hygiene, server configuration).

---
*Completed as part of the Networkwalks Cybersecurity Internship — Batch B084, Week 4.***
