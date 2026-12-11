# ISO 27001 Control Implementation Plan

**Document ID:** PLAN-IMP-001  
**Organization:** Hilltop Guest House  
**Framework Alignment:** ISO/IEC 27001:2022 Annex A  
**Version:** 1.0  
**Effective Date:** 21 November 2026  
**Plan Owner:** Compliance Coordinator  
**Approved By:** Business Owner  

---

## 1. Overview & Prioritization Strategy
This Control Implementation Plan translates the findings from the **ISO 27001 Gap Analysis** (`reports/gap_analysis.md`) and **Risk Register** (`reports/risk_register.csv`) into concrete remediation tasks, assigned owners, and target completion dates for **Hilltop Guest House**.

Remediation is structured into three risk-driven phases over a 90-day rollout window (November 2026 – February 2027):
- **Phase 1 (Immediate / Days 1–30 — Critical Risk Quick Wins):** Remediate Critical risks (Score 20–25) involving default credentials, network client isolation, physical lock controller security, and baseline policy rollout.
- **Phase 2 (Short-Term / Days 31–60 — Authentication, Backups & Configuration):** Establish formal authentication controls, isolated secondary backups, secure software baselines, and physical cabling/equipment maintenance procedures.
- **Phase 3 (Medium-Term / Days 61–90 — Supplier Governance, Disposal & Verification):** Enforce third-party vendor security assessments, certified media disposal workflows, staff training verification, and internal audit sign-off.

---

## 2. Control Implementation Roadmap

| Action ID | Risk ID(s) | ISO 27001:2022 Control | Target Asset(s) | Concrete Action & Deliverable | Risk Rating | Action Owner | Target Due Date | Verification / Success Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **IMP-01** | Risk 13 | **A.8.9** Configuration management | Electronic Door Lock System Controller | Immediately change all default administrator passwords/PINs on the Electronic Door Lock Controller; document credential storage in the encrypted IT vault. | Critical (25) | Maintenance Lead & IT Administrator | 28 Nov 2026 | Default login fails; new complex password verified and logged in credential inventory. |
| **IMP-02** | Risk 5, 6, 15, 16 | **A.8.20** Network security & **A.8.22** Segregation of networks | Guest Wi-Fi Access Points (Mesh) & Smart TV Units | Change default admin credentials on all mesh APs and Smart TVs; enable AP client isolation; verify VLAN firewall isolation from internal PMS/POS networks; document network SOP. | Critical (20) | IT Administrator / Network Admin | 05 Dec 2026 | Penetration/ping test confirms guest devices cannot reach internal VLANs or peer clients. |
| **IMP-03** | Risk 11 | **A.5.15** Access control & **A.5.20** Supplier agreements | Guest Database (PII & Booking History) | Publish and enforce the **Access Control Policy** (`POL-ACP-002`) and **Acceptable Use Policy** (`POL-AUP-001`); define RBAC matrix for guest PII access and collect signed staff acknowledgements. | Critical (25) | Compliance Coordinator & Front Desk Manager | 10 Dec 2026 | 100% signed policy acknowledgements; PMS/DB permissions match RBAC matrix. |
| **IMP-04** | Risk 7, 8 | **A.8.5** Secure authentication & **A.8.9** Configuration management | Property Management System (PMS) | Enforce strong password rules (12+ chars) and MFA for all PMS accounts; document secure PMS configuration baseline and test system restore procedure. | Critical (25) | Operations Manager & IT Administrator | 20 Dec 2026 | MFA active on all PMS logins; documented baseline config and restore test report saved. |
| **IMP-05** | Risk 9, 14 | **A.8.13** Information backup | Online Booking Portal & Employee/Payroll Server | Configure automated daily offsite/isolated secondary backups separate from the web server and local payroll server; encrypt backups (AES-256) and execute a test restoration. | Critical (20) | IT Administrator & Finance Manager | 30 Dec 2026 | Isolated backup logs confirm daily runs; documented test restore completed without data loss. |
| **IMP-06** | Risk 12 | **A.7.12** Cabling security | CCTV Surveillance System & NVR | Inspect all CCTV and NVR cable runs; install protective conduit/tamper-resistant covers in accessible corridors and lock the Security Room NVR cabinet; establish quarterly inspection checklist. | Critical (25) | Security Officer & Maintenance Lead | 10 Jan 2027 | Physical inspection sign-off confirming zero exposed cables and locked NVR enclosure. |
| **IMP-07** | Risk 1, 3 | **A.7.13** Equipment maintenance | Front Desk Management Terminals & POS Terminals | Establish a formal quarterly maintenance and patching schedule (OS/POS firmware updates, antivirus checks, hardware inspection) aligned with the CIA triad and PCI-DSS. | High (16) | Front Desk Manager, Restaurant Manager & IT Admin | 20 Jan 2027 | Signed maintenance schedule and Q1 patching/inspection log completed. |
| **IMP-08** | Risk 2, 4, 17 | **A.7.14** Secure disposal or re-use of equipment | Front Desk Terminals, POS Terminals & Backup Hard Drives | Document and enforce a Secure Disposal & Re-Use SOP requiring certified data sanitization (NIST SP 800-88) or physical destruction before hardware retirement/re-use, with signed disposal certificates. | Critical (25) | IT Administrator & Compliance Coordinator | 02 Feb 2027 | Approved Disposal SOP and Equipment Disposal Log template active in GRC repository. |
| **IMP-09** | Risk 10 | **A.5.23** Information security for use of cloud services | Online Booking Portal Provider | Request formal security attestations (ISO 27001, SOC 2 Type II, or PCI-DSS AoC) and SLA/DPA addenda from the online booking portal vendor; evaluate alternative certified vendors if non-compliant. | Critical (25) | Business Owner & Compliance Coordinator | 15 Feb 2027 | Vendor compliance dossier filed or vendor transition plan approved by Business Owner. |
| **IMP-10** | All Risks | **A.6.3** Information security awareness, education and training | All Hotel & Restaurant Staff | Conduct mandatory security awareness, phishing, PCI-DSS handling, and policy training for all full-time, part-time, and seasonal staff; perform initial monthly PMS/booking log audit. | High (16) | Compliance Coordinator | 20 Feb 2027 | 100% staff training completion log and first monthly access audit report signed off. |

---

## 3. Governance, Tracking & Reporting
- **Bi-Weekly Progress Reviews:** The **Compliance Coordinator** will track task status against target due dates and report blockers to the **Business Owner** every two weeks.
- **Evidence Collection:** For every completed action (`IMP-01` through `IMP-10`), the assigned Action Owner must upload verification artifacts (screenshots, configuration exports, signed checklists, or vendor certificates) to the GRC evidence folder for internal audit readiness.
- **Risk Register Updates:** Upon verification of each control, the Compliance Coordinator will update the corresponding residual risk score in `reports/risk_register.csv` and report residual risk posture during the annual Management Review.
