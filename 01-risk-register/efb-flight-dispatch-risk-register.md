# Artifact 1: EASA Part-IS & ISO/IEC 27001:2022 Risk Register
**System in Scope:** Airline Ground Operations & Maintenance Planning Web Portal (Cloud-Hosted SaaS)  
**Regulatory Alignment:** EASA `IS.I.OR.205` / `IS.I.OR.210` / `IS.I.OR.245` & ISO/IEC 27001:2022 `Clause 6.1.2` / `Clause 8.2`

---

## 1. Scoring Rubric (Defined per ISO 27001 Clause 6.1.2)
* **Likelihood (1–5):** `1` Rare (air-gapped/physical) | `2` Unlikely (internal VPN only) | `3` Possible (authenticated web/vendor portal) | `4` Likely (public internet-facing service) | `5` Almost Certain (known unpatched public exposure)
* **Aviation Safety Severity (1–5):** `1` Negligible (admin only) | `2` Minor (brief workflow delay) | `3` Major (dispatch/maintenance portal outage requiring manual fallback) | `4` Hazardous (corrupted maintenance/crew-duty records affecting flight readiness) | `5` Catastrophic (systemic compromise of flight-critical safety data)
* **Risk Levels (`L × S`):** `1–4` Low | `5–9` Medium | `10–15` High | `16–25` Critical

---

## 2. Active Risk Register

| Risk ID | Asset & Threat Scenario | Impacted Attributes (`IS.I.OR.245`) | Inherent (`L × S`) | Controls (`ISO 27001 Annex A`) | Treatment (`IS.I.OR.210`) & Rationale | Residual (`L × S`) | Risk Owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | **Maintenance Records Web Portal:** An attacker compromises a planner's login credentials via phishing and alters aircraft inspection due dates in the database. | **Integrity, Authenticity** | `4 × 4 = 16` (**Critical**) | `A.5.17` Authentication (MFA)<br>`A.5.18` Access Rights<br>`A.8.15` Audit Logging | **Mitigate:** Enforce hardware/app MFA for all portal logins, restrict write permissions by role, and log every record edit with user ID and timestamp. *Likelihood drops `4 → 1`; Severity remains `4`.* | `1 × 4 = 4` (**Low**) | Maintenance Operations Manager |
| **RSK-02** | **Shared Corporate SSO (`IS.I.OR.200`):** Non-operational office staff (HR/Marketing) share the same cloud identity directory and network segment as the flight-dispatch portal, creating a lateral-movement path. | **Confidentiality, Integrity, Availability** | `3 × 4 = 12` (**High**) | `A.8.22` Network Segregation<br>`A.8.2` Privileged Access | **Mitigate:** Separate flight-operations cloud environments from general corporate IT networks and require separate privileged admin accounts. *Likelihood drops `3 → 1`.* | `1 × 4 = 4` (**Low**) | Information Security Manager |
| **RSK-03** | **Third-Party Crew Scheduling API (`IS.I.OR.235`):** External vendor API suffers a 6-hour outage or sends corrupted pilot rest-period data, risking illegal crew scheduling. | **Availability, Integrity, Authenticity** | `3 × 4 = 12` (**High**) | `A.5.19` Supplier Security<br>`A.8.28` Input Validation<br>`A.5.30` ICT Continuity | **Mitigate:** Validate all incoming API payloads against strict data-range rules before import, maintain offline CSV export backups, and enforce a 2-hour vendor incident alert SLA (`IS.I.OR.230`). | `2 × 3 = 6` (**Medium**) | Flight Dispatch Lead |
| **RSK-04** | **Production Database Backup Failure (`A.8.13`):** Ransomware or accidental deletion wipes live dispatch schedules, and untested cloud backups fail during restore. | **Availability** | `3 × 3 = 9` (**Medium**) | `A.8.13` Information Backup<br>`A.5.30` ICT Continuity | **Mitigate:** Configure immutable (write-once) daily backups in a separate cloud region and run documented quarterly restore drills. *Likelihood drops `3 → 1`.* | `1 × 3 = 3` (**Low**) | Cloud Infrastructure Lead |
| **RSK-05** | **Staging Environment Data Exposure (`A.8.11`):** Developers copy unmasked live crew contact and license records into a test database with looser access controls. | **Confidentiality** | `3 × 2 = 6` (**Medium**) | `A.8.11` Data Masking<br>`A.8.10` Information Deletion | **Mitigate:** Replace live production database dumps with anonymized/synthetic test data and auto-delete staging snapshots after 14 days. *Likelihood drops `3 → 1`.* | `1 × 2 = 2` (**Low**) | Engineering Quality Lead |
