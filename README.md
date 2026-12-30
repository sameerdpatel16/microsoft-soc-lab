# Microsoft Sentinel SOC Lab

![Microsoft Sentinel](https://img.shields.io/badge/SIEM-Microsoft%20Sentinel-0078D4)
![Defender XDR](https://img.shields.io/badge/EDR-Defender%20XDR-0078D4)
![KQL](https://img.shields.io/badge/Query-KQL-5C2D91)
![MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-C8102E)

A hands-on Security Operations Centre (SOC) lab that recreates a small company environment, attacks it, and then detects, investigates and responds to each attack using Microsoft Sentinel, Microsoft Defender XDR and KQL.

The goal is to practise the full analyst workflow: **simulate → detect → investigate → respond → document**.

---

## Architecture

```mermaid
flowchart LR
    subgraph Local["Local lab (VMware Fusion)"]
        KALI["Kali Linux<br/>Attacker"]
        WIN["Windows 11 Pro<br/>Endpoint (victim)"]
    end

    subgraph Cloud["Microsoft cloud"]
        ENTRA["Entra ID<br/>Test users"]
        M365["Microsoft 365<br/>Exchange Online"]
        MDE["Defender for Endpoint<br/>(EDR)"]
        SENT["Microsoft Sentinel<br/>(SIEM)"]
    end

    KALI -- "attacks" --> WIN
    KALI -- "password spray" --> ENTRA
    WIN -- "telemetry" --> MDE
    WIN -- "Security / PowerShell events" --> SENT
    ENTRA -- "sign-in + audit logs" --> SENT
    M365 -- "email + mailbox audit" --> SENT
    MDE -- "alerts + device events" --> SENT
```

---

## Lab Components

| Component | Role |
|---|---|
| **Windows 11 Pro (ARM64)** | Employee endpoint and attack target |
| **Kali Linux (ARM64)** | Attacker machine |
| **Microsoft 365 / Entra ID** | Company identities, email and sign-ins |
| **Microsoft Defender for Endpoint** | EDR: endpoint alerts, device timeline, response actions |
| **Microsoft Sentinel** | SIEM: log collection, KQL analytics rules, incidents |
| **Atomic Red Team** | Simulates MITRE ATT&CK techniques on the endpoint |
| **VMware Fusion** | Hosts the local VMs on an isolated NAT network |

---

## Endpoint Logging

Windows logging was hardened beyond the defaults so attacker activity leaves usable evidence:

| Setting | Event ID | Why it matters |
|---|---|---|
| Audit Process Creation | **4688** | Records every process that starts |
| Include command line in process creation events | **4688** | Shows the exact command an attacker ran |
| PowerShell Script Block Logging | **4104** | Captures PowerShell code, including obfuscated scripts |

---

## Attack Scenarios

| # | Scenario | MITRE ATT&CK | Main data sources |
|---|---|---|---|
| 1 | Password spray against Entra ID users | T1110.003, T1078.004 | `SigninLogs` |
| 2 | Phishing email with malicious link | T1566.002 | `EmailEvents`, `UrlClickEvents` |
| 3 | Malicious PowerShell and persistence on the endpoint | T1059.001, T1027.010, T1053.005 | `DeviceProcessEvents`, `SecurityEvent` |
| 4 | Business email compromise (mailbox forwarding rule) | T1114.003, T1098.003 | `OfficeActivity`, `AuditLogs` |

---

## Detection Engineering

Each detection is written in KQL and saved as a Sentinel analytics rule. For every rule:

- **Logic:** what behaviour it looks for and why
- **MITRE ATT&CK mapping:** technique ID and tactic
- **Data source:** the table(s) it queries
- **Thresholds and tuning:** how false positives were reduced
- **Test:** the simulated attack used to confirm it fires

Example detection logic by scenario:

| Scenario | Detection idea |
|---|---|
| Password spray | One source IP failing sign-ins across many accounts in a short window |
| Password spray | A successful sign-in after repeated failures from the same IP |
| Phishing | A user clicking a URL from a suspicious or newly seen sender |
| PowerShell | PowerShell launched with an encoded command (`-enc`) |
| Persistence | New scheduled task created from a command line |
| BEC | New inbox rule forwarding mail to an external address |
| BEC | A user added to a privileged directory role |

---

## Incident Response Workflow

Every scenario is handled the way a SOC analyst would handle a real alert:

1. **Triage:** is the alert a true positive, false positive or benign?
2. **Investigate:** pivot across sign-in, endpoint and email logs to build a timeline
3. **Contain:** isolate the device, disable the account, revoke sessions or remove malicious rules
4. **Document:** write an incident report covering summary, timeline, evidence, impact, response and recommendations

---

## Repository Structure

```
microsoft-soc-lab/
├── detections/     # KQL analytics rules with MITRE ATT&CK mapping
├── incidents/      # Incident reports for each attack scenario
├── setup/          # Lab build and configuration notes
└── README.md
```

---

## Skills Demonstrated

- SIEM operations and KQL detection engineering (Microsoft Sentinel)
- EDR investigation and response (Microsoft Defender for Endpoint / XDR)
- Identity and sign-in log analysis (Entra ID)
- Email and phishing investigation (Microsoft 365)
- Windows event log analysis (4688, 4104)
- Adversary emulation with Atomic Red Team
- Alert triage, threat hunting and incident reporting
- Mapping detections to MITRE ATT&CK

---

## Safety

All attacks run only against VMs and a trial Microsoft 365 tenant created for this lab. No production systems or real user accounts are involved.

---

## Author

**Sameer Dushyant Patel**
CompTIA Security+
[LinkedIn](https://linkedin.com/in/sdp16) · [GitHub](https://github.com/sameerdpatel16)
