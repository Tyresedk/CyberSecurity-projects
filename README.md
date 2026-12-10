# SOC Analyst Home Lab

Hands-on security operations projects built in a Microsoft Azure free-trial tenant and in a local VirtualBox lab. Each project has a **step-by-step guide with my own screenshots** and a **remediation** section, so you can see what I built and how I built it.

**Tyrese de Klerk** · Cybersecurity graduate (Higher Certificate in Information Systems: Cybersecurity, Eduvos, 2025) · CompTIA A+, Network+, Security+ · Microsoft AZ-900, SC-200 · looking for entry-level SOC Analyst, Cybersecurity Analyst, IAM Analyst and IT Support roles (remote, South Africa)

---

## The projects

| # | Project | What I built | Main tools |
|---|---|---|---|
| 1 | [Sentinel honeypot](01-sentinel-honeypot/README.md) | An internet-facing Windows VM collecting real RDP brute-force attacks, a detection rule, incident triage and an NSG block | Azure VM, Log Analytics, Microsoft Sentinel, KQL |
| 2 | [Log analysis & KQL](02-log-analysis-kql/README.md) | Hunting queries on the honeypot data, saved queries, hunting-query registration with MITRE mapping, a pinned dashboard | Sentinel Logs and Hunting, KQL |
| 3 | [SOAR playbook](03-soar-playbook/README.md) | A Logic App that emails the team on a new incident, branches on severity and tags the incident, attached by an automation rule | Logic Apps, Sentinel automation |
| 4 | [Defender for Cloud](04-defender-for-cloud/README.md) | Secure Score review, recommendation triage, security contact setup and a Key Vault disk-encryption workflow | Defender for Cloud, Key Vault |
| 5 | [Entra ID & IAM](05-entra-id-iam/README.md) | Test users and a group, Conditional Access policies, SSPR and a least-privilege custom role | Microsoft Entra ID, Azure RBAC |
| 6 | [Threat intelligence](06-threat-intelligence/README.md) | OTX indicators loaded into Sentinel, KQL matching and a scheduled detection rule | AlienVault OTX, Sentinel TI, KQL |
| 7 | [Defender for Endpoint](07-defender-for-endpoint/README.md) | Device onboarding, EICAR alert, a custom detection rule, and a full response: isolate, scan, release | Microsoft Defender XDR |
| 8 | [Splunk SIEM](08-splunk-siem/README.md) | A local Splunk with a Windows forwarder, searches, a 3-panel dashboard and an alert | Splunk Enterprise, Universal Forwarder, SPL |

---

## Remediation at a glance

Detecting an attack is half the job. Every project ends with a remediation section: what I did, or the recommended response.

| Project | Remediation |
|---|---|
| 1 Sentinel honeypot | NSG **Deny** rule for the attacking IP, with the priority lesson (lowest number wins); incident resolved with a documented comment |
| 2 Log analysis | Recommended actions from the findings: block attacking IPs, stop exposing RDP, harden accounts, promote hunting queries to detections |
| 3 SOAR playbook | Automated email notification and incident tagging, plus a recommended analyst response for High-severity incidents |
| 4 Defender for Cloud | Security contact notification settings and Key Vault disk-encryption settings |
| 5 Entra ID & IAM | MFA, legacy-auth blocking, SSPR and least-privilege access as preventive controls, plus a recommended compromised-account response |
| 6 Threat intelligence | Recommended response to a match, plus a positive-control test for the detection |
| 7 Defender for Endpoint | **Isolate, full antivirus scan, verify in the Action center, release**, all timestamped |
| 8 Splunk | Recommended account-lockout response with a verification search |

## Skills and frameworks

| Area | Where it shows up |
|---|---|
| **SIEM and detection engineering**: KQL, SPL, analytics rules, hunting queries, dashboards | 1, 2, 6, 8 |
| **Incident triage and response**: classify, comment, contain, remediate, verify | 1, 7 |
| **SOAR / automation**: Logic Apps, automation rules | 3 |
| **Cloud security posture**: Secure Score, recommendations, Key Vault | 4 |
| **Identity and access**: Conditional Access, MFA, SSPR, RBAC, sign-in logs | 5 |
| **Threat intelligence**: OTX, STIX indicators, IOC matching | 6 |
| **EDR**: onboarding, process trees, custom detections, device isolation | 7 |

**MITRE ATT&CK mapping:** T1110 Brute Force (Credential Access) in Projects 1 and 2, T1059 Command and Scripting Interpreter (Execution) in Project 7.

## Repository layout

```text
soc-home-lab/
├── README.md                      <- you are here
├── 01-sentinel-honeypot/          README.md + images/
├── 02-log-analysis-kql/
├── 03-soar-playbook/
├── 04-defender-for-cloud/
├── 05-entra-id-iam/
├── 06-threat-intelligence/
├── 07-defender-for-endpoint/
└── 08-splunk-siem/
```

Each project folder holds one `README.md` (numbered steps) and an `images/` folder with the screenshots in the order they appear.

## Lab environment

- **Azure (Projects 1 to 7):** a 30-day free-trial subscription, region *South Africa North*, everything in one resource group, `rg-soc-lab`, so tear-down is one delete. Defender for Cloud used the free Foundational CSPM tier only.
- **Local (Project 8):** VirtualBox on a Windows PC with an Ubuntu VM for Splunk and a Windows 10 VM as the log source.
- **Naming note:** my honeypot VM is called `vm-honepot` in the screenshots (a typo I kept rather than rebuild). The guides tell you to name yours `vm-honeypot`.
- **Safety:** the honeypot is deliberately exposed to the internet. Do not copy that setup anywhere that matters, and delete the resource group when you are done.

## About the screenshots

All screenshots are my own, taken while doing the work. Before publishing I **blurred** (grey boxes): my account and sign-in details, Azure tenant and subscription IDs, the honeypot VM's public IP address, and device and product IDs. Public IP addresses of attackers and threat-intelligence indicators are left visible on purpose.
