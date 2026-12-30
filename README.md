# Microsoft Sentinel SOC Lab

A hands-on Security Operations Centre (SOC) lab built to practise real analyst work: simulating attacks, detecting them, investigating alerts and writing incident reports.

## Lab setup
- Windows 11 endpoint (victim) and Kali Linux (attacker) running in VMware Fusion
- Microsoft 365 tenant with Entra ID test users
- Microsoft Sentinel (SIEM) and Microsoft Defender XDR (EDR)
- Atomic Red Team for simulating MITRE ATT&CK techniques

## Attack scenarios
1. Password spray against Entra ID accounts
2. Phishing email and malicious link click
3. Malicious PowerShell and persistence on the endpoint
4. Business email compromise (mailbox forwarding rule)

## Repo structure
- `detections/` - KQL detection rules mapped to MITRE ATT&CK
- `incidents/` - incident reports for each scenario
- `setup/` - lab build notes

## Status
In progress. Local lab built, endpoint logging configured. Sentinel integration and attack scenarios coming next.
