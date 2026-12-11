# Access Control Policy

**Document ID:** POL-ACP-002  
**Organization:** Hilltop Guest House  
**Framework Alignment:** ISO/IEC 27001:2022 (Annex A.5.15 – Access Control, A.5.16 – Identity Management, A.5.17 – Authentication Information, A.5.18 – Access Rights, A.8.2 – Privileged Access Rights, A.8.3 – Information Access Restriction, A.8.5 – Secure Authentication)  
**Version:** 1.0  
**Effective Date:** 21 November 2026  
**Review Cycle:** Annual  
**Policy Owner:** Compliance Coordinator & IT Administrator  
**Approved By:** Business Owner  

---

## 1. Purpose
The purpose of this Access Control Policy is to establish formal requirements for granting, managing, authenticating, reviewing, and revoking logical and physical access to Hilltop Guest House information systems, facilities, and sensitive data. Proper access governance prevents unauthorized access to guest Personally Identifiable Information (PII), payment card environments, operational systems, and guest accommodations.

## 2. Scope
This policy governs all user identities, authentication mechanisms, role permissions, and physical access controls across Hilltop Guest House, covering:
- **Core Systems & Applications:** Property Management System (PMS), Online Booking Portal & Website admin console, Payment Gateway Service API, Accounting & Financial Software, Cloud Email & Communications Suite (Microsoft), and Electronic Door Lock System Controller.
- **Data Repositories:** Guest Database (PII & Booking History), Employee Records & Payroll Data (local server), and encrypted Backup External Hard Drives.
- **Network & Physical Infrastructure:** Main Office Wi-Fi Router & Firewall, Guest Wi-Fi Access Points (Mesh), Smart TV management interfaces, Front Desk and POS terminals, Back Office Server Rack, Security Room/CCTV NVR, and all 20 guest rooms.

## 3. Policy Statements

### 3.1 Core Access Principles
- **Least Privilege:** Users shall be granted only the minimum level of logical and physical access necessary to perform their assigned job responsibilities.
- **Need-to-Know:** Access to sensitive repositories—including the Guest Database (PII), payment records, CCTV footage, and Employee/Payroll records—is restricted strictly to authorized personnel whose duties require it.
- **Segregation of Duties:** Critical financial, administrative, and system administration tasks must be separated where feasible (e.g., front-desk staff process bookings, while the Finance Manager and Business Owner oversee refunds, accounting reconciliation, and payroll).

### 3.2 User Account Provisioning & Lifecycle Management
- **Unique Identification:** Every employee, manager, and contractor must be assigned a unique individual user account. Shared or generic accounts (such as "frontdesk1" or "admin") are strictly prohibited on the PMS, POS terminals, booking portal, and administrative laptops.
- **Onboarding & Approval:** New user access requests must be approved by the relevant department lead (Front Desk Manager, Restaurant Manager, Finance Manager, or General Manager) and provisioned by the IT Administrator prior to system use.
- **Role Changes & Transfers:** When an employee changes roles (e.g., moving from seasonal restaurant staff to front-desk reception), previous role permissions must be revoked before or simultaneously with granting new permissions.
- **Termination & Offboarding:** Upon voluntary or involuntary termination, all logical access (PMS, POS, Microsoft email, VPN/admin portals) and physical access (master keycards, office/safe keys) must be revoked **immediately** (within 2 hours for standard departures, and prior to or at the exact time of notice for involuntary terminations).

### 3.3 Role-Based Access Control (RBAC) Matrix
Access to Hilltop Guest House systems is assigned according to standardized operational roles:
- **Business Owner / General Manager:** Administrative oversight across PMS reporting, financial summaries, and policy approvals; privileged system changes require IT Administrator coordination.
- **IT Administrator:** Privileged administrative access to Main Office Router/Firewall, Guest Wi-Fi mesh controllers, Electronic Door Lock Controller software, Microsoft 365 tenant, and local server maintenance.
- **Front Desk & Reservations Staff:** Standard user access to PMS check-in/check-out modules, reservation schedules, and guest keycard issuance; restricted from bulk guest database exports, system configuration, and payroll data.
- **Restaurant & Bar Staff:** Role-restricted POS terminal PIN/login for order entry and card terminal processing; no access to PMS guest PII, back-office financial software, or administrative networks.
- **Finance Manager & HR:** Restricted access to Accounting & Financial Software, Payment Gateway reconciliation reports, and the isolated Employee Records & Payroll local server.
- **Housekeeping & Maintenance Lead:** Physical keycard access limited to assigned shift schedules and service areas; Maintenance Lead holds restricted administrative access to Electronic Door Lock Controller maintenance functions under IT oversight.

### 3.4 Password & Secure Authentication Standards (ISO A.5.17 & A.8.5)
- **Elimination of Default Credentials:** All vendor default passwords and PINs on hardware and software—specifically **Guest Wi-Fi Access Points**, **Smart TV administrative menus**, **Electronic Door Lock System Controllers**, routers, and NVR devices—must be changed prior to deployment and verified quarterly.
- **Password Complexity:** Passwords for administrative and standard accounts must be at least **12 characters** long (14+ characters for privileged/admin accounts) and combine uppercase letters, lowercase letters, numbers, and special characters. Passwords must not be reused across systems or written down.
- **Multi-Factor Authentication (MFA):** MFA is mandatory for all remote access, Cloud Email & Communications Suite accounts, PMS administrative accounts, Online Booking Portal management consoles, Payment Gateway dashboards, and Accounting Software.
- **Session Lock & Timeout:** Front Desk terminals, POS terminals, and administrative workstations must automatically lock after no more than **5 minutes** of inactivity (2 minutes for POS terminals) and require re-authentication.

### 3.5 Privileged Access & Network Access Control
- Privileged/administrator accounts must be separate from daily operational accounts and used strictly for system maintenance, patching, and configuration changes.
- Network access is enforced via VLAN segmentation and firewall rules isolating Guest Wi-Fi and Smart TVs from internal administrative, PMS, POS, and CCTV networks, with AP client isolation enabled on guest networks.

### 3.6 Physical Access Controls
- Access to the **Back Office Server Rack**, **Security Room (CCTV NVR)**, and **Back Office Safe** (containing encrypted backup drives) is restricted solely to the Business Owner, General Manager, and IT Administrator.
- Front-desk keycard encoders must remain inside the protected reception perimeter and never be left unattended while logged in.

### 3.7 Periodic Access Reviews
- **Monthly:** The Compliance Coordinator and IT Administrator audit PMS and Online Booking Portal access logs for anomalies.
- **Quarterly:** Department heads review active user accounts, role privileges, and physical keycard assignments to remove dormant or unnecessary access.

## 4. Compliance & Exceptions
Any temporary exception to this policy requires documented risk justification approved in writing by the **Compliance Coordinator** and **Business Owner** with a defined expiration date. Non-compliance is subject to disciplinary action under Hilltop Guest House HR and GRC policies.
