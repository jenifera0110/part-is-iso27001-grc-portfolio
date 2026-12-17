# EASA Part-IS & ISO/IEC 27001:2022 Incident Response & 72-Hour Reporting Playbook
**System in Scope:** Airline Ground Operations & Maintenance Planning Web Portal (Cloud-Hosted SaaS)  
**Regulatory Alignment:** EASA `IS.I.OR.215` (Safety Reporting), `IS.I.OR.220` (Incident Response), `IS.I.OR.230` (External Reporting) & ISO/IEC 27001:2022 `Annex A.5.24–5.28`  
**Document Version:** v1.0 | **Owner:** Information Security & Compliance Specialist

---

## 1. Purpose & Dual-Track Triage Rule
Unlike standard corporate IT incident response (which focuses only on system uptime and GDPR data breaches), **EASA Part-IS** requires immediate triage to determine whether an information security incident has **actual or potential impact on aviation safety** (`IS.I.OR.200(a)`).

Every security event passes through a mandatory **2-gate triage** within 2 hours of detection:
* **Gate 1 — Information Security Impact (`ISO 27001 A.5.25`):** Was confidentiality, integrity, availability, or authenticity compromised?
* **Gate 2 — Aviation Safety Impact (`EASA IS.I.OR.215` & `IS.I.OR.230`):** Could the event degrade aircraft airworthiness, corrupt maintenance due dates, or disrupt flight-dispatch readiness?
  * **If YES (Safety-Impacting):** Triggers mandatory **Safety Management System (SMS)** escalation (`IS.I.OR.215`) AND the **72-hour regulatory reporting clock** to the competent authority (`LBA` / `EASA`) under `IS.I.OR.230`.
  * **If NO (Corporate IT / Administrative Only):** Handled via standard IT incident procedures (`SOP-IR-02`); logged internally without aviation authority notification.

---

## 2. End-to-End Incident & Regulatory Reporting Workflow

| Phase | Target Timeline | Responsible Role | Required Actions & Objective Audit Evidence (`A.5.28`) |
| :--- | :--- | :--- | :--- |
| **1. Detection & Logging** | `T + 0 hours` | Security Operations / Cloud Engineering | Log initial alert in Incident Tracker (`INC-XXXX`) with UTC timestamp, affected system, and preserved audit logs (`A.8.15`). |
| **2. Safety & Severity Triage** | `Within 2 hours` | Information Security & Compliance Specialist + Flight Ops SME | Classify severity (`P1–P4`) and complete the **Aviation Safety Impact Checklist**. Notify **Safety Manager** immediately if safety-relevant (`IS.I.OR.215`). |
| **3. Containment & Eradication** | `Within 4 hours` (P1) | Cloud Infrastructure & Engineering Lead | Isolate compromised accounts/API keys, block malicious traffic, or fail over to verified clean backup (`A.8.13`) while preserving forensic evidence. |
| **4. Initial Authority Notification** | **Within 72 hours** (`IS.I.OR.230(a)`) | Information Security Manager (approved by Accountable Manager) | Submit initial notification to the **LBA / Competent Authority** and affected aviation customers (`IS.I.OR.230(b)`) containing known facts, affected systems, and initial safety impact. |
| **5. Root-Cause Analysis (RCA)** | `Within 14 days` | Compliance Specialist & Engineering Lead | Conduct blameless RCA (`ISO 27001 Clause 10.2` / `A.5.27`), identify control failures, and update the Risk Register (`IS.I.OR.205`). |
| **6. Follow-Up Authority Report** | `Within 30 days` (`IS.I.OR.230(c)`) | Information Security Manager | Submit formal follow-up report detailing root cause, permanent corrective actions (CAPA), and verification evidence. |

---

## 3. Worked Tabletop Scenario (How This Playbook Runs in Practice)
* **Scenario:** Automated alerts detect unauthorized API queries altering aircraft inspection due dates inside the Maintenance Records Web Portal.
* **Gate 2 Safety Determination:** **YES (Hazardous — Severity 4).** Corrupted maintenance records could lead to an aircraft operating past a mandatory inspection interval.
* **Execution:**
  1. Compromised service account revoked within 25 minutes; database restored to verified pre-incident snapshot (`T - 1 hour`).
  2. Safety Manager notified at `T + 1.5 hours` to place affected aircraft tail numbers on manual engineering verification hold (`IS.I.OR.215`).
  3. Initial Part-IS notification filed with the LBA at `T + 36 hours` (well inside the **72-hour** statutory limit under `IS.I.OR.230`).
