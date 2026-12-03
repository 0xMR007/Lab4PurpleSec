# Scenarios

This directory contains documentation and resources for cybersecurity scenarios that can be performed in the **Lab4PurpleSec** environment.

> **Detection baseline**: the "Default detection" columns below record what Suricata (pfSense) and Wazuh detected with their **default rules** when the scenarios were first run. Custom rules have since been written and tested. They are documented, with their limitations, in [DETECTION/](../DETECTION/README.md) (work in progress).

## Available Scenarios

The following scenarios are documented and can be executed in the lab:

### 1. Web Application Exploitation (WAN → DMZ)

- **Objective**: Exploit a vulnerable web application exposed in the DMZ to achieve remote code execution (RCE) and obtain a reverse shell.

- **Red Team skills**:
  - Web application testing
  - Vulnerability identification (RCE / command injection)
  - Enumeration
  - Reverse shell & basic post-exploitation

> **Note**: The Red Team skills above are examples and are not exhaustive.

**Blue Team - detection status (default rules)**

| Attack step | Default detection | Source | Custom rule |
|---|---|---|---|
| Reverse shell (WAN → DMZ) | Partial: 2 Suricata alerts forwarded to Wazuh | Suricata | 9100002 → 100311 |
| Web exploitation (bWAPP) | Not detected by Wazuh; traces only in Nginx logs | Nginx, Suricata | 100200 / 100201, 9100001 → 100310 |
| Code execution in the container | Not covered | auditd | 100300, correlated with the web layer by 100301 |

**Known gaps (default rules):** Nginx request bodies and Docker context are not logged or forwarded to Wazuh. Custom rules and the remaining gaps: [DETECTION/scenario-1-web-exploitation.md](../DETECTION/scenario-1-web-exploitation.md).

---

### 2. Active Directory Attacks – Kerberoasting & AS-REP Roasting (LAN → AD)

- **Objective**: Enumerate an Active Directory environment, abuse Kerberos misconfigurations, recover credentials, and compromise a domain-joined workstation.

- **Red Team skills**:
  - Active Directory enumeration
  - Kerberos abuse (Kerberoasting, AS-REP Roasting)
  - Password / hash cracking

> **Note**: The Red Team skills above are examples and are not exhaustive.

**Blue Team - detection status (default rules)**

| Attack step | Default detection | Source | Custom rule |
|---|---|---|---|
| Aggressive network scan (Nmap) | Detected: large volume of Suricata alerts | Suricata | Not needed |
| Anonymous enumeration | Partial: "anonymous logon" alerts on the DC agent | Wazuh | Planned |
| Kerberoasting | Poorly detected on the DC (few or no alerts) | Wazuh (Windows events) | 100100 / 100101 |
| AS-REP Roasting | Poorly detected on the DC (few or no alerts) | Wazuh (Windows events) | 100102 / 100103 |
| Remote execution (psexec) / service creation | Detected on the workstation (critical Wazuh alerts, 1 Suricata alert) | Wazuh, Suricata | Not needed |

**Known gaps (default rules):** Kerberos activity (TGS/AS requests) is not covered by default rules. Custom rules and the remaining gaps: [DETECTION/scenario-2-active-directory.md](../DETECTION/scenario-2-active-directory.md).

---

## Next steps

Evidence (screenshots, log excerpts) and measurements (delays, false positives) for the custom rules, tracked in [DETECTION/](../DETECTION/README.md).

## Documentation

- [00-lab-overview.md](00-lab-overview.md) - Lab topology, components and scenario index.
- [scenario-1-web-exploitation.md](scenario-1-web-exploitation.md) - Scenario 1: web application exploitation (WAN → DMZ).
- [scenario-2-active-directory.md](scenario-2-active-directory.md) - Scenario 2: Active Directory attacks on GOAD (Kerberoasting & AS-REP Roasting).
- [../DETECTION/](../DETECTION/README.md) - Detection rules, telemetry and limitations for both scenarios.

For more information about the lab setup and architecture, refer to the main [README.md](../README.md) in the project root.