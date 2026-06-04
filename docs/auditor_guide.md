\# ISMS Compliance Verification Guide for Internal Auditors

\## Document ID: DCFB-ISMS-DOC-002



\## 1. Access Control Verification (ISO A.5.15 / A.5.16)

\* \*\*Auditor Action:\*\* Request a random sample of 10 active corporate directory user accounts.

\* \*\*Evidence Required:\*\* Verify the `MFAStatus` attribute is set to `Enforced` across all sample records. Inspect the Active Directory password policy configuration dump.



\## 2. Technical Vulnerability Verification (ISO A.8.19)

\* \*\*Auditor Action:\*\* Review the patching dashboard reports from the last 60 days.

\* \*\*Evidence Required:\*\* Match discovered high/critical CVE dates against system deployment logs to confirm remediation occurred within the mandated 48-hour or 7-day policy windows.



\## 3. Physical Security Walkthrough (ISO A.7.7)

\* \*\*Auditor Action:\*\* Perform an unannounced after-hours physical security inspection of the operations floor.

\* \*\*Evidence Required:\*\* Log any instances of exposed paper documents containing client PII or unsecured interactive sessions left logged into terminal systems.

