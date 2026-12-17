# Wazuh & Sysmon SOC Detection Lab

![Status](https://img.shields.io/badge/Status-Active-success)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Telemetry](https://img.shields.io/badge/Telemetry-Sysmon-orange)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)

An enterprise-style **Blue Team / Detection Engineering homelab** built to simulate real-world SOC operations: ingesting granular endpoint telemetry, authoring custom SIEM detection rules, validating alerts against adversary simulations (**Atomic Red Team**), and documenting Tier-2 incident response reports.

---

## 🏗️ Lab Architecture

```text
[ Attacker / Red Team ]               [ Monitored Endpoints ]                 [ SIEM / Blue Team ]
  Kali Linux (Optional)  ──scans──►  Windows 10/11 (Sysmon + Wazuh Agent) ──►  Ubuntu 22.04/24.04
  & Atomic Red Team                  Kali / Ubuntu (Wazuh Agent)          ──►  (Wazuh Manager,
                                                                                Indexer & Dashboard)
```

| Component | OS / Platform | Role |
| :--- | :--- | :--- |
| **SIEM Server** | Ubuntu 22.04 / 24.04 LTS | All-in-one Wazuh Manager, Indexer, and Dashboard |
| **Windows Endpoint** | Windows 10 / 11 Eval | Primary victim host running **Sysmon** (SwiftOnSecurity config), Wazuh Agent, and **Atomic Red Team** |
| **Linux / Kali Endpoint** | Kali Linux (or Ubuntu) | Secondary monitored agent & optional network attacker host |
| **Network** | Isolated Host-Only + NAT | Keeps attack simulations contained off the production LAN |

---

## 🎯 Objectives & Skills Demonstrated
* **SIEM Deployment & Tuning:** All-in-one Wazuh installation, agent enrollment, and custom XML rule authoring (`local_rules.xml`).
* **Endpoint Telemetry Analysis:** Deploying Microsoft Sysmon (`Event ID 1`, `3`, `10`, `11`) and correlating process trees with Windows Security Event Logs.
* **Adversary Simulation:** Executing controlled tests via **Atomic Red Team** mapped directly to **MITRE ATT&CK** techniques.
* **Incident Response Documentation:** Producing executive-ready Tier-2 escalation reports featuring IOCs, timelines, decoded payloads, and false-positive tuning notes.

---

## 🚨 Incident Reports & Detections

| Incident ID | Technique | MITRE ATT&CK | Detection Rule | Report |
| :--- | :--- | :--- | :--- | :--- |
| `INC-001` | Encoded PowerShell Execution | `T1059.001` | Wazuh Rule `100105` (Custom) | [Read Report](./incidents/INC-001-encoded-ps.md) |
| `INC-002` | LSASS Credential Dumping | `T1003.001` | Sysmon Event ID 10 | [Read Report](./incidents/INC-002-lsass-dump.md) |
| `INC-003` | SSH Brute-Force Attack | `T1110.001` | Wazuh Rule `100110` (Custom) | [Read Report](./incidents/INC-003-ssh-bruteforce.md) |

*(Update links above as you publish each completed report.)*

---

## 📂 Repository Structure

```text
wazuh-sysmon-detection-lab/
├── README.md                      # Lab overview, architecture, and incident index
├── rules/
│   └── local_rules.xml            # Custom Wazuh XML detection rules
├── incidents/
│   ├── INC-001-encoded-ps.md      # Tier-2 Incident Report for T1059.001
│   ├── INC-002-lsass-dump.md      # Tier-2 Incident Report for T1003.001
│   └── INC-003-ssh-bruteforce.md  # Tier-2 Incident Report for T1110.001
└── screenshots/
    ├── wazuh-alert-t1059.png      # Dashboard & JSON alert evidence
    └── sysmon-event-tree.png      # Parent-child process inspection
```

---

## ⚙️ Quick Start Summary
1. Deploy the all-in-one **Wazuh Server** on Ubuntu using `wazuh-install.sh -a`.
2. Install **Sysmon** (with SwiftOnSecurity config) and the **Wazuh Agent** on the Windows endpoint; forward `Microsoft-Windows-Sysmon/Operational` in `ossec.conf`.
3. Add custom detection rules from [`rules/local_rules.xml`](./rules/local_rules.xml) to `/var/ossec/etc/rules/local_rules.xml` and restart `wazuh-manager`.
4. Run controlled **Atomic Red Team** tests, capture JSON telemetry/screenshots, and document findings in `/incidents/`.

---

## 👤 Author
**Lane Sidner** — SOC Analyst | IT & Network Security  
[LinkedIn](https://linkedin.com/in/lane-sidner) • [GitHub](https://github.com/Lnsydnr)
