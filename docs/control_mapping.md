\# Dell Cash Flow Bank — ISO 27001 GRC Control Mapping Matrix

\## Document ID: DCFB-ISMS-DOC-001

\## Objective: Technical Implementation Alignment



| ISO 27001:2022 Control | Corporate Policy Reference | Technical Implementation / Guardrail |

| :--- | :--- | :--- |

| \*\*A.5.15 Access Control\*\* | Access Control Policy (Sec 2.1) | RBAC enforced via Active Directory Domain Services (AD DS). |

| \*\*A.5.16 Identity Mgmt\*\* | Access Control Policy (Sec 2.2) | Mandatory Entra ID Multi-Factor Authentication (MFA). |

| \*\*A.7.7 Clear Desk \& Screen\*\* | Clean Desk Policy (Sec 2.2) | GPO: "Interactive logon: Machine inactivity limit" set to 900s. |

| \*\*A.8.14 Redirection / Malicious\*\* | Patch Management Policy (Sec 2.1) | Snort/Suricata IDS signatures configured for network segments. |

| \*\*A.8.19 Technical Vuln Mgmt\*\* | Patch Management Policy (Sec 2.2) | Automated weekly vulnerability scanning engine passes. |

