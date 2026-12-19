# ⚔️ Ethical Hacking & Security Labs

This directory documents authorized, hands-on security exercises focused on network reconnaissance, service enumeration, vulnerability analysis, controlled exploitation, and defensive security concepts. All exploitation exercises are conducted in isolated lab environments or against systems for which permission has been granted.

## Lab Index

| Lab | Title | Status | Primary Focus |
| :--- | :--- | :--- | :--- |
| **01** | [Metasploitable 2 — FTP Enumeration & VSFTPD 2.3.4 Backdoor Assessment](./Lab-01-Metasploitable2-VSFTPD-Exploitation/) | **Phase 1 core exploitation completed** | Nmap reconnaissance, anonymous FTP checks, VSFTPD 2.3.4 validation, root-level impact verification |
| **02** | Metasploitable 2 — SMB/Samba Assessment | Planned | SMB enumeration, configuration review, vulnerability validation |
| **03** | Metasploitable 2 — Additional Network Services | Planned | IRC, NFS, database and web-service assessment |
| **04** | Defensive Monitoring and Detection | Deferred | Wazuh/SIEM monitoring, event analysis and detection validation |

## Current lab environment

| System | Role | Host-only IP |
|---|---|---|
| Kali Linux | Testing workstation | `192.168.56.101` |
| Metasploitable 2 | Intentionally vulnerable target | `192.168.56.102` |

The broader assessment is in progress. Each phase will be documented separately with verified results, evidence, limitations, and remediation recommendations.
