\# Dell Cash Flow Bank — Information Security Management System (ISMS)

\## Document ID: DCFB-ISMS-POL-001  

\## Security Domain: Identity \& Access Management (IAM)

\## Reference Standard: ISO/IEC 27001:2022 Annex A 5.15, 5.16, 5.18 \& A.8.2



\---



\## 1. Objective

The objective of this policy is to establish strict logical access control guardrails to protect Dell Cash Flow Bank's core banking applications, customer Personally Identifiable Information (PII), and financial database assets from unauthorized access, modification, or exposure.



\## 2. Policy Statements



\### 2.1 Principle of Least Privilege \& Need-to-Know

\* Access to all financial transaction environments and production databases shall be restricted by default.

\* Employees shall only be granted the minimum logical access rights necessary to fulfill their specific daily operational job duties.

\* Access must be explicitly approved by the asset owner and the Information Security team before provisioning.



\### 2.2 User Identification and Authentication

\* Every user interacting with corporate IT systems must be assigned a unique, non-shareable corporate account identifier.

\* \*\*Multi-Factor Authentication (MFA)\*\* is mandatory for all access methods, including local corporate network logins, cloud environments, and remote VPN connections.

\* Shared or generic administrative accounts are strictly prohibited unless explicitly authorized for system services and tightly managed through a Privileged Access Management (PAM) vault.



\### 2.3 Password Complexity Standards

All user-managed passwords and passphrases must align with the following technical configuration constraints:

\* Minimum length of fourteen (14) characters.

\* Must include at least one uppercase letter, one lowercase letter, one numerical digit, and one special character (e.g., !, @, #, $, %).

\* Passwords must be rotated every ninety (90) days.

\* System configurations must enforce a history lock preventing the reuse of the last five (5) passwords.



\### 2.4 Account Lockout and Session Management

\* Accounts shall be automatically locked out for a duration of thirty (30) minutes after a maximum of five (5) consecutive invalid login attempts.

\* Inactive user sessions shall automatically terminate or invoke a secure screen lock after fifteen (15) minutes of inactivity.



\---



\## 3. Compliance \& Enforcement

Any employee or contractor found to have violated this policy—including credential sharing or bypassing MFA controls—will be subject to immediate disciplinary actions, up to and including termination of employment and legal escalation.

