# -NETWORKWALKS-WK4-Black-box-Penetration-Test
# Penetration Testing Report – Mediroza General Hospital

**Networkwalks Academy | Batch B083 | Week 4**

[![Status](https://img.shields.io/badge/Status-Completed-success)]()
[![Type](https://img.shields.io/badge/Engagement-Black--box-blue)]()
[![Risk](https://img.shields.io/badge/Overall%20Risk-Critical-red)]()

---

## Overview

This repository contains the professional penetration testing report for a **full black-box security assessment** of the Mediroza General Hospital web application (`https://medirozahospital.com`).

The engagement was conducted as part of the **Networkwalks Cybersecurity Internship** (Batch B083, Week 4) under written authorization in a controlled educational environment.

> **Disclaimer**: This project was performed strictly for educational purposes with explicit written permission. The techniques demonstrated must **never** be applied to any system without proper authorization.

---

## Engagement Details

| Item                  | Detail                                      |
|-----------------------|---------------------------------------------|
| **Client**            | Mediroza General Hospital                   |
| **Target**            | https://medirozahospital.com                |
| **Engagement Type**   | Full Black-box Penetration Test             |
| **Batch / Week**      | B083 \| Week 4                              |
| **Duration**          | 5 Days                                      |
| **Tester**            | Teo Sebego                                  |
| **Date**              | November 2026                               |
| **Authorization**     | Written authorization provided by Networkwalks |
| **Classification**    | Confidential                                |

---

## Project Milestones

| Milestone | Objective                                      | Status |
|-----------|------------------------------------------------|--------|
| **M1**    | Initial Access – Retrieve 3 patient PDF reports | ✅     |
| **M2**    | Data Extraction – Crack encryption on all 3 PDFs | ✅     |
| **M3**    | Critical Data Exposure – Staff salaries & shareholders | ✅     |
| **M4**    | Professional Penetration Testing Report        | ✅     |

---

## Key Findings

| ID | Finding                                          | Severity  |
|----|--------------------------------------------------|-----------|
| 1  | Username Enumeration                             | Medium    |
| 2  | SQL Injection Authentication Bypass              | **Critical** |
| 3  | Unauthorized Access to Confidential Patient Reports | High   |
| 4  | Weak PDF Password Protection                     | High      |
| 5  | Directory Listing & Metadata Leakage             | Medium    |
| 6  | Exposed Database Backup (Staff Salaries & Shareholders) | **Critical** |

**Overall Risk Rating: CRITICAL**

---

## Attack Chain Summary

1. **Reconnaissance** – Identified Patient Portal, Staff Login, and interesting paths via `robots.txt` (`/patient/`, `/staff/`, `/old/`).
2. **Exploitation** – SQL Injection in the Patient Portal login form allowed complete authentication bypass.
3. **Data Extraction** – Retrieved 3 confidential password-protected patient pathology reports and recovered weak encryption passwords offline.
4. **Critical Exposure** – Metadata in one of the PDFs pointed to a legacy `/old/` directory containing an unauthenticated database backup with staff payroll and shareholder details.
5. **Reporting** – Full professional report with evidence, risk ratings, and remediation guidance.

---

## Repository Structure

```
.
├── README.md
├── Mediroza_Penetration_Testing_Report_B083_with_Evidence.pdf
└── evidence/
    └── (screenshots and supporting files)
```

---

## Tools Used

- Kali Linux
- Browser (manual testing + DevTools)
- curl / WhatWeb / WHOIS
- John the Ripper / pdf2john
- qpdf / ExifTool
- Networkwalks password-cracker utility

---

## Recommendations (Summary)

- Implement parameterized queries / prepared statements (eliminate SQL Injection)
- Use generic authentication error messages
- Disable directory listing and remove exposed backups from the web root
- Enforce strong, unique passwords for document encryption
- Strip sensitive metadata from documents before distribution
- Apply proper server-side authorization on all sensitive endpoints

---

## Author

**Teo Sebego**  
Cybersecurity Internship – Networkwalks Academy  
Batch B083 | Week 4

---

## License & Disclaimer

This report and repository are for **educational and portfolio purposes only**.  
All testing was performed with written authorization in a controlled environment.  
Do not use these techniques against any system without explicit permission from the owner.
