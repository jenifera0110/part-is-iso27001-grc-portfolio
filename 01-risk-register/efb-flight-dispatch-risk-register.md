# Artifact 1: EASA Part-IS & ISO/IEC 27001:2022 Risk Register
**System in Scope:** AeroCloud EFB Sync & Flight Dispatch API (AWS `eu-central-1` Frankfurt)  
**Regulatory Alignment:** EASA `IS.I.OR.205` / `IS.I.OR.210` / `IS.I.OR.245` & ISO/IEC 27001:2022 `Clause 6.1.2` / `Clause 8.2`  
**Document Version:** v1.0 | **Review Cycle:** Semi-Annual or Upon Significant Change (`IS.I.OR.255`)

---

## 1. Aviation Safety Consequence & Risk Scoring Matrix
Unlike standard corporate IT risk registers (which measure financial or GDPR loss), EASA Part-IS evaluates consequence severity primarily by **potential impact on aviation safety** (`AMC1 IS.I.OR.205(a)`):

* **Likelihood (1–5):** `1` Rare | `2` Unlikely | `3` Possible | `4` Likely | `5` Almost Certain
* **Aviation Safety Severity (1–5):**
  * `1` **Negligible:** Back-office administrative impact; zero effect on flight operations or airworthiness.
  * `2` **Minor:** Operational inconvenience; crew/dispatch workload slightly increased; safety margins unaffected.
  * `3` **Major:** Significant degradation of flight-planning or maintenance data reliability; requires manual fallback procedures.
  * `4` **Hazardous:** Corrupted weight-and-balance, NOTAM, or navigation data delivered to cockpit EFB; potential reduction in safety margins.
  * `5` **Catastrophic:** Systemic compromise of safety-critical flight/airworthiness systems endangering aircraft flight safety.
* **Inherent / Residual Risk Score (`L × S`):** `1–4` Low | `5–9` Medium | `10–15` High | `16–25` Critical

---

## 2. Active Risk Register (EFB & Dispatch Scope)

| Risk ID | Asset & Threat Scenario | Impacted Attributes (`IS.I.OR.245`) | Inherent (`L × S`) | Existing Controls (`ISO 27001 Annex A`) | Treatment (`IS.I.OR.210`) & Action Plan | Residual (`L × S`) | Risk Owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | **Flight Dispatch REST API:** Unauthorized modification of aircraft Zero-Fuel Weight (ZFW) or fuel-burn payload via compromised OAuth2 service token. | **Integrity, Authenticity** | `3 × 5 = 15` (**High**) | `A.5.15` Access Control<br>`A.8.24` TLS 1.3 mTLS<br>`A.8.15` Immutable API Audit Logs | **Mitigate:** Enforce short-lived JWTs (15 min), cryptographic payload signing (HMAC-SHA256) verified by cockpit EFB app, and automated anomaly alerts (`A.8.16`). | `1 × 5 = 5` (**Medium**) | Head of FlightOps Engineering |
| **RSK-02** | **Shared Identity Boundary (`IS.I.OR.200`):** Corporate marketing/HR Entra ID tenant shares federated SSO permissions with production EFB cloud admin roles, enabling lateral pivot after phishing. | **Confidentiality, Integrity, Availability** | `4 × 4 = 16` (**Critical**) | `A.5.18` Access Rights<br>`A.8.2` Privileged Access | **Mitigate:** Isolate production aviation cloud identity into a dedicated tenant with hardware FIDO2 MFA and Privileged Identity Management (PIM) just-in-time elevation. | `1 × 4 = 4` (**Low**) | Information Security Manager |
| **RSK-03** | **Third-Party Weather/NOTAM Feed (`IS.I.OR.235`):** Upstream meteorological data provider suffers 6-hour outage or injects malformed NOTAM records into dispatch briefing packages. | **Availability, Authenticity** | `3 × 4 = 12` (**High**) | `A.5.19` Supplier Security<br>`A.5.30` ICT Continuity | **Mitigate:** Implement dual-provider automated failover, strict JSON schema validation before EFB ingestion, and contractual 2-hour incident notification SLA (`IS.I.OR.230`). | `2 × 3 = 6` (**Medium**) | Vendor & Operations Lead |
| **RSK-04** | **CI/CD Supply Chain (`A.8.28`):** Compromised open-source npm/Python dependency introduces malicious code into EFB release build pipeline. | **Integrity, Authenticity** | `3 × 4 = 12` (**High**) | `A.8.9` Config Mgmt<br>`A.8.28` Secure Coding<br>`A.8.32` Change Mgmt | **Mitigate:** Lock dependency hashes, enforce automated SCA/SAST pipeline gates, require two-person peer review on `main`, and sign release artifacts (`Sigstore`). | `1 × 4 = 4` (**Low**) | DevSecOps Lead |
| **RSK-05** | **EFB Ground Wi-Fi Sync at Outstations:** Aircraft EFB tablets fail to download updated navigation charts during short turnarounds due to airport cellular throttling. | **Availability** | `3 × 3 = 9` (**Medium**) | `A.8.13` Offline Cache<br>`A.5.30` Continuity | **Retain / Accept:** EFB retains last-valid AIRAC cycle offline for 72 hours; Dispatch follows manual PDF briefing fallback SOP (`OPS-SOP-14`). Accepted by Accountable Manager. | `2 × 2 = 4` (**Low**) | Flight Operations Director |
