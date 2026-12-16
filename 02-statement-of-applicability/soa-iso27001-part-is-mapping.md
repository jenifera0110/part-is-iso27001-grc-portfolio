# Integrated Statement of Applicability (SoA) & Control Matrix
**System in Scope:** Airline Ground Operations & Maintenance Planning Web Portal (Cloud-Hosted SaaS)  
**Regulatory Alignment:** ISO/IEC 27001:2022 `Clause 6.1.3(d)`, EASA Part-IS `IS.I.OR.200–260`, & EU NIS2 Directive  
**Document Version:** v1.0 | **Approved By:** Information Security Manager

---

## 1. Purpose & Regulatory Mapping Logic
Per **ISO/IEC 27001:2022 Clause 6.1.3(d)**, this Statement of Applicability documents all four Annex A control themes, the justification for each inclusion or exclusion, the current implementation status, and how each control satisfies **EASA Part-IS** and **NIS2** obligations.

* **Total Annex A Controls (2022 Edition):** 93 Controls
* **Applicable Controls:** 85 Controls (`78 Implemented`, `7 In Progress via Risk Treatment Plan`)
* **Excluded Controls:** 8 Controls (Physical data-center hardware controls delegated to ISO 27001-certified cloud provider `AWS eu-central-1`, verified via annual SOC 2 / ISO certificate review)

---

## 2. Core Control Matrix (Representative Cross-Framework Mapping)

| Control ID | ISO/IEC 27001:2022 Control | EASA Part-IS Mapping | NIS2 Mapping | Applicable? | Status | Justification & Objective Audit Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A.5.1** | Policies for information security | `IS.I.OR.200(a)` (ISMM) | Art. 21(2)(a) | **Yes** | **Implemented** | Information Security Policy approved annually by Accountable Manager; published on internal portal (`DOC-POL-01`). |
| **A.5.7** | Threat intelligence | `IS.I.OR.205(d)` | Art. 21(2)(e) | **Yes** | **In Progress** | Subscribed to CERT-Bund & aviation ISAC advisories; weekly triage log linking critical CVEs to risk register (`Due: Q2`). |
| **A.5.15** | Access control | `IS.I.OR.245` | Art. 21(2)(i) | **Yes** | **Implemented** | Role-Based Access Control (RBAC) enforced across maintenance and dispatch portals; quarterly access review logs (`AUD-IAM-04`). |
| **A.5.17** | Authentication information | `IS.I.OR.245` | Art. 21(2)(j) | **Yes** | **Implemented** | Mandatory phishing-resistant MFA enforced for all portal users and cloud administrators; SSO policy config screenshot. |
| **A.5.19** | Information security in supplier relationships | `IS.I.OR.235` | Art. 21(2)(d) | **Yes** | **Implemented** | Security addenda required for third-party crew-scheduling API vendors, including mandatory 2-hour incident notification SLAs. |
| **A.5.23** | Information security for use of cloud services | `IS.I.OR.235` | Art. 21(2)(d) | **Yes** | **Implemented** | Cloud Shared Responsibility Matrix documented (`DOC-CLD-02`); annual review of AWS ISO 27001 certificate and exit plan. |
| **A.5.24** | Incident management planning & preparation | `IS.I.OR.220` | Art. 21(2)(b) | **Yes** | **Implemented** | Incident Response Playbook (`SOP-IR-01`) defines safety-impact triage, SMS escalation, and 72-hour LBA/EASA reporting (`IS.I.OR.230`). |
| **A.5.30** | ICT readiness for business continuity | `IS.I.OR.220(b)` | Art. 21(2)(c) | **Yes** | **In Progress** | RTO (4 hours) and RPO (1 hour) defined for dispatch portal; semi-annual failover drill scheduled (`Due: Q2`). |
| **A.6.3** | Information security awareness, education & training | `IS.I.OR.240(c)` | Art. 21(2)(g) | **Yes** | **Implemented** | Mandatory onboarding and annual role-based security & aviation safety awareness training; LMS completion records (98%). |
| **A.7.1** | Physical security perimeters | `IS.I.OR.245` | Art. 21(2)(i) | **Yes (Office)** / **Excluded (DC)** | **Implemented** | Badge-controlled entry at Berlin office (`DOC-PHY-01`); physical server-hall perimeter controls excluded as cloud-hosted (`AWS`). |
| **A.8.2** | Privileged access rights | `IS.I.OR.245` | Art. 21(2)(i) | **Yes** | **Implemented** | Dedicated admin accounts separated from daily corporate email; time-bound elevation logged in identity provider. |
| **A.8.9** | Configuration management | `IS.I.OR.245` | Art. 21(2)(e) | **Yes** | **Implemented** | Hardened cloud infrastructure baselines defined via Infrastructure-as-Code with automated drift alerts. |
| **A.8.11** | Data masking | `IS.I.OR.245` | Art. 21(2)(h) | **Yes** | **Implemented** | Production crew and maintenance records anonymized before loading into staging/QA environments (`SOP-QA-03`). |
| **A.8.13** | Information backup | `IS.I.OR.220(b)` | Art. 21(2)(c) | **Yes** | **Implemented** | Daily automated immutable backups replicated cross-region; quarterly restore verification logs (`LOG-BKP-12`). |
| **A.8.15** | Logging | `IS.I.OR.250` | Art. 21(2)(b) | **Yes** | **Implemented** | Centralized, tamper-evident audit logs retained for 24 months with NTP clock synchronization (`A.8.17`). |
| **A.8.28** | Secure coding | `IS.I.OR.245` | Art. 21(2)(e) | **Yes** | **Implemented** | Mandatory peer code review, automated dependency vulnerability scanning (SCA), and static analysis (SAST) before release. |
