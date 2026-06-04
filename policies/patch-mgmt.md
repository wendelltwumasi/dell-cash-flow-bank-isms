\# Dell Cash Flow Bank — Information Security Management System (ISMS)

\## Document ID: DCFB-ISMS-POL-002  

\## Security Domain: Endpoint \& Software Security

\## Reference Standard: ISO/IEC 27001:2022 Annex A 8.19 \& A.8.14



\---



\## 1. Objective

The objective of this policy is to establish a systematic framework for identifying, acquiring, testing, and deploying security patches across all Dell Cash Flow Bank infrastructure assets. This minimizes vulnerability windows and mitigates the risk of exploitation against core banking systems, servers, and endpoints.



\## 2. Policy Statements



\### 2.1 Asset Discovery and Vulnerability Scanning

\* An up-to-date inventory of all hardware, operating systems, and third-party software must be maintained automatically.

\* Routine, automated vulnerability scans must be conducted weekly across all production, staging, and corporate network segments.

\* High-risk zones, including internet-facing applications and transactional databases, will undergo continuous vulnerability monitoring.



\### 2.2 Patch Classification and Deployment Timelines

Upon the release of a security patch or disclosure of a Common Vulnerabilities and Exposures (CVE) rating, patches must be deployed in accordance with the following strict risk-based windows:



| Vulnerability Severity | Common Vulnerability Scoring System (CVSS) | Deployment Timeline |

| :--- | :--- | :--- |

| \*\*Critical\*\* | 9.0 – 10.0 | Within 48 Hours |

| \*\*High\*\* | 7.0 – 8.9 | Within 7 Days |

| \*\*Medium\*\* | 4.0 – 6.9 | Within 30 Days |

| \*\*Low\*\* | 0.1 – 3.9 | Within 90 Days or next scheduled cycle |



\### 2.3 Pre-Deployment Testing Guardrails

\* No patch shall be deployed directly into production environments without prior evaluation.

\* Patches must first be deployed in a dedicated staging environment that mirrors production architecture to test for system instability, software conflicts, or performance degradation.

\* A documented \*\*Rollback Plan\*\* must be finalized before deploying Critical or High patches to production to ensure rapid system recovery in the event of a deployment failure.



\### 2.4 Emergency Patching Protocol

\* In the event of an active zero-day exploitation or a critical threat to core banking operations, the Chief Information Security Officer (CISO) or designated SecOps Lead can authorize emergency patching bypass protocols.

\* Emergency patches can bypass standard maintenance windows but must still undergo accelerated safety verification where feasible.



\---



\## 3. Compliance \& Enforcement

Patching metrics, compliance percentages, and failed deployment logs will be reviewed monthly by the IT Operations and Security steering committee. Unpatched systems exceeding their defined deployment windows without an approved risk acceptance waiver will be automatically isolated from the corporate network.

