# Active Directory Security Assessment and Hardening Framework

> **Industry Project — 32040 | University of Technology Sydney**
> Supervisor: Dr. Hoang Dinh

A controlled enterprise-style Active Directory security assessment and hardening framework, validated through a structured Simulated Attack Chain. The project evaluates how common identity, service, and monitoring weaknesses enable attacker progression — and measures how layered defensive controls reduce both attack feasibility and detection gaps.

---

## Project Overview

The environment consists of four systems:

| Host | Role | Purpose |
|------|------|---------|
| DC1 | Windows Server — Domain Controller | AD DS, DNS, Kerberos, LDAP, domain policy |
| EMP01 | Windows 10 — Domain Workstation | Standard employee endpoint / post-compromise target |
| ATTACKER | Kali Linux | Internal adversary position for controlled validation |
| SIEM-SERVER | Ubuntu — Splunk Enterprise | Centralised log ingestion, correlation, and alerting |

The domain (`adityacorp.local`) was configured with realistic enterprise conditions: partial hardening, centralised Splunk logging, Sysmon, and operational administrator access — not an intentionally broken lab.

---

## Methodology

The assessment follows a **defensive-first, validation-driven** approach:

1. **Baseline** — Configure a realistic enterprise AD environment with partial controls
2. **Pre-Hardening Attack Chain** — Execute an 8-stage simulated attack to identify weaknesses, detection gaps, and control failures
3. **Harden** — Apply a layered hardening framework across identity, protocols, endpoint, credential protection, and SIEM detection
4. **Post-Hardening Re-Execution** — Re-run the same attack chain to measure disruption at each stage

---

## Simulated Attack Chain (8 Stages)

| Stage | Attacker Objective | MITRE ATT&CK |
|-------|--------------------|--------------|
| 1 | Network and service enumeration | T1046 |
| 2 | SMB and domain reconnaissance | T1135 |
| 3 | Kerberos user validation | T1110.003 |
| 4 | Password spraying | T1110.003 |
| 5 | Access validation on EMP01 | T1078 |
| 6 | Service misconfiguration → privilege escalation | T1574 |
| 7 | LSASS credential extraction | T1003.001 |
| 8 | Domain enumeration using elevated credentials | T1087 |

---

## Hardening Framework

| Control Domain | Key Controls |
|----------------|-------------|
| Identity | Stronger password policy (12 char min), account lockout, complexity |
| SMB & Legacy Protocols | SMBv1 disabled, SMB signing enforced, anonymous enumeration blocked |
| NTLM & LDAP | NTLM restricted for domain accounts, LDAP signing required |
| Remote Access | RDP allow/deny policy, firewall scoping to approved hosts |
| Credential Protection | RunAsPPL enabled for LSASS, Defender tamper protection |
| Endpoint Execution | Software Restriction Policies — default Disallowed |
| Audit & SIEM | Advanced audit policy, Sysmon, PowerShell script block logging, Defender telemetry forwarded to Splunk |
| Splunk Detections | Password spraying, unusual logon source, DC process execution, RDP to DC, Defender malware/tampering, LSASS/credential attack alerts |

---

## Post-Hardening Outcomes

| Attack Stage | Pre-Hardening | Post-Hardening |
|---|---|---|
| Credential access | Spraying succeeded | Disrupted — stronger policy + lockout |
| Privilege escalation | Service binary abuse → SYSTEM | Blocked — execution control + Defender |
| Credential extraction | LSASS accessible | Constrained — RunAsPPL + Defender alerts |
| Domain enumeration | DC1 fully enumerated | Not reached — chain halted earlier |

---

## Repository Contents

| File | Description |
|------|-------------|
| `AD-Security-Assessment-Hardening-Framework-Final-Report.pdf` | Full technical report including baseline config, attack chain analysis, hardening framework, and post-hardening validation |
| `Pre-Hardening-MITRE-ATTACK-Chain-Mapping.xlsx` | MITRE ATT&CK technique mapping for the baseline attack chain with Splunk event correlations |
| `Post-Hardening-MITRE-ATTACK-Chain-Mapping.xlsx` | Re-execution mapping showing control impact at each attack stage |
| `Splunk-Mapped-Raw-Evidence-Logs.txt` | Raw Windows Security event log export with Splunk metadata, mapped to attack chain steps |

---

## Key Technologies

`Active Directory` `Splunk Enterprise` `Sysmon` `Windows Defender` `MITRE ATT&CK` `Kerberos` `SMB` `NTLM` `LDAP` `PowerShell` `Kali Linux` `SPL` `LSASS` `RunAsPPL` `Software Restriction Policies`

---

## Skills Demonstrated

- Active Directory architecture and domain hardening
- Detection engineering with Splunk SPL correlation alerts
- MITRE ATT&CK framework mapping (offensive and defensive)
- Credential attack patterns: password spraying, LSASS dumping
- Privilege escalation via service misconfiguration
- Windows audit policy and Sysmon telemetry configuration
- Blue team validation methodology: attack → detect → harden → re-test

---

## Ethical Statement

This project was conducted in a fully isolated, controlled lab environment for academic and educational purposes. No real systems, networks, or credentials were targeted. All techniques are documented in a defensive context to support security assessment and hardening practices.

---

## Author

**Aditya Satam** — aspiring SOC Analyst
[github.com/aditya777-dev](https://github.com/aditya777-dev)
