# Project 6 — Threat Intelligence: OTX indicators, TI matching and a detection rule

> **Platform:** AlienVault OTX + Microsoft Sentinel (in the Defender portal)

Threat intelligence (TI) turns "this IP is known to be bad" into something a SIEM can act on. This project takes a public feed, loads a set of indicators into Sentinel, checks whether any of them appear in the honeypot's logs, then automates that check as a scheduled analytics rule.

## What this demonstrates

- Finding and judging a public threat-intel source (AlienVault **OTX** pulses)
- Creating **TI objects** (STIX indicators) in Sentinel: IPv4 pattern, indicator type, confidence, tags and validity
- Correlating indicators with log tables in **KQL** (`let` + `in`, `union` across tables)
- Turning a hunting query into a **scheduled analytics rule**
- Interpreting a "no match" result and knowing how to test the pipeline

## Workflow

```mermaid
flowchart LR
    A["OTX pulse<br/>SSH Brute-Force Honeypot Live"] --> B["10 IPv4 indicators<br/>entered as TI objects"]
    B --> C["ThreatIntelIndicators<br/>table"]
    C --> D["KQL match against<br/>SecurityEvent and other tables"]
    D --> E["Analytics rule<br/>TI Match Alert"]
    E --> F["Incident if an indicator<br/>appears in the logs"]
```

## Before you start

- The Sentinel workspace `law-soc-lab` and the honeypot logs from [Project 1](../01-sentinel-honeypot/README.md).
- A free **AlienVault OTX** account (https://otx.alienvault.com).

---

## Part A — Choose indicators from OTX

OTX groups indicators of compromise into **pulses**. I picked a pulse whose topic matches the lab: brute-force attackers.

**1. Search for the pulse.** In OTX search for `SSH Brute-Force Honeypot Live` and open it. The pulse description says every host is banned for 3 hours and reported for abuse, and it is tagged *Bruteforce, Brute-Force, SSH, Honeypot*.

<p align="center"><a href="images/08-otx-search-ssh-bruteforce-pulse.png"><img src="images/08-otx-search-ssh-bruteforce-pulse.png" alt="OTX search results: the pulse &quot;SSH Brute-Force Honeypot Live&quot; at the top" width="640"></a><br><sub><em>OTX search results: the pulse &quot;SSH Brute-Force Honeypot Live&quot; at the top</em></sub></p>

<p align="center"><a href="images/09-otx-pulse-detail.png"><img src="images/09-otx-pulse-detail.png" alt="The pulse page: description, tags and groups" width="640"></a><br><sub><em>The pulse page: description, tags and groups</em></sub></p>

**2. Read the indicators.** Scroll to **Threat infrastructure**. Each row is an **IPv4** address with the role `bruteforce`. The table is live (the pulse had hundreds of thousands of entries when I looked), so I copied **10 IPv4 addresses** from it.

<p align="center"><a href="images/10-otx-pulse-indicators-table.png"><img src="images/10-otx-pulse-indicators-table.png" alt="Threat infrastructure table: IPv4 indicators with role bruteforce" width="640"></a><br><sub><em>Threat infrastructure table: IPv4 indicators with role bruteforce</em></sub></p>

> **Source quality.** An OTX pulse is community-contributed. Treat it as a lead, not a verdict: IPs get reused, and a pulse about SSH brute-forcing says nothing certain about RDP attacks on a Windows VM.

---

## Part B — Add the indicators to Sentinel

**3. Open Threat intelligence.** Go to **Microsoft Sentinel → Threat management → Threat intelligence → New → TI object**. The portal banner explains that the TI tables were upgraded to hold threat actors, attack patterns and other objects, which is why this project queries the **`ThreatIntelIndicators`** table (older guides use `ThreatIntelligenceIndicator`).

<p align="center"><a href="images/11-sentinel-threat-intelligence-new-menu.png"><img src="images/11-sentinel-threat-intelligence-new-menu.png" alt="Threat intelligence page: New &gt; TI object" width="640"></a><br><sub><em>Threat intelligence page: New &gt; TI object</em></sub></p>

**4. Fill in the indicator.** For each IP:

- **Object type:** Indicator
- **Pattern:** *Pattern builder* → **IPv4 address** → the IP. The portal writes the STIX pattern for you, for example `[ ipv4-addr:value = '103.187.178.26' ]`
- **Name:** `otx-<ip>-ssh brute force`
- **Indicator types:** Malicious activity
- **Confidence:** `70`
- **Tags:** `malicious-activity`
- **Valid from / until:** about 30 days (mine ran 2 Oct to 1 Nov 2026)

Wait for **"No conflict found."**, then click **Add**. **Add and duplicate** keeps the form open so the next IP is quicker.

> **Tip.** Typing the addresses by hand is fine for ten IPs in a lab. Check each one against the source afterwards.

<p align="center"><a href="images/12-ti-object-first-ip.png"><img src="images/12-ti-object-first-ip.png" alt="New TI object: Indicator, IPv4 address pattern, generated STIX pattern and name; &quot;No conflict found.&quot;" width="900"></a><br><sub><em>New TI object: Indicator, IPv4 address pattern, generated STIX pattern and name; &quot;No conflict found.&quot;</em></sub></p>

**5. Optional: kill chain phase.** The *Kill chains* section lists the MITRE ATT&CK tactics as phases. Brute-force activity fits **CredentialAccess**.

<p align="center"><a href="images/13-ti-object-kill-chain-phases.png"><img src="images/13-ti-object-kill-chain-phases.png" alt="New TI object: the kill chain phase dropdown listing the MITRE ATT&amp;CK tactics" width="640"></a><br><sub><em>New TI object: the kill chain phase dropdown listing the MITRE ATT&amp;CK tactics</em></sub></p>

**6. Re-open an indicator to check it.** Click a row to see the **Edit indicator** panel with its pattern, name and type.

<p align="center"><a href="images/14-ti-object-edit-indicator.png"><img src="images/14-ti-object-edit-indicator.png" alt="Edit indicator panel: IPv4 pattern and indicator type Malicious activity" width="900"></a><br><sub><em>Edit indicator panel: IPv4 pattern and indicator type Malicious activity</em></sub></p>

<details>
<summary>The other IPv4 indicator forms (3rd to 9th)</summary>

<p align="center"><a href="images/01-ti-object-ip-3.png"><img src="images/01-ti-object-ip-3.png" alt="New TI object: next OTX IPv4 indicator" width="900"></a><br><sub><em>New TI object: next OTX IPv4 indicator</em></sub></p>

<p align="center"><a href="images/02-ti-object-ip-4.png"><img src="images/02-ti-object-ip-4.png" alt="New TI object: another OTX IPv4 indicator (4 indicators so far)" width="900"></a><br><sub><em>New TI object: another OTX IPv4 indicator (4 indicators so far)</em></sub></p>

<p align="center"><a href="images/03-ti-object-ip-5.png"><img src="images/03-ti-object-ip-5.png" alt="New TI object: another OTX IPv4 indicator (5 so far)" width="900"></a><br><sub><em>New TI object: another OTX IPv4 indicator (5 so far)</em></sub></p>

<p align="center"><a href="images/04-ti-object-ip-6.png"><img src="images/04-ti-object-ip-6.png" alt="New TI object: another OTX IPv4 indicator (6 so far)" width="900"></a><br><sub><em>New TI object: another OTX IPv4 indicator (6 so far)</em></sub></p>

<p align="center"><a href="images/05-ti-object-ip-7.png"><img src="images/05-ti-object-ip-7.png" alt="New TI object: another OTX IPv4 indicator (7 so far)" width="900"></a><br><sub><em>New TI object: another OTX IPv4 indicator (7 so far)</em></sub></p>

<p align="center"><a href="images/06-ti-object-ip-8.png"><img src="images/06-ti-object-ip-8.png" alt="New TI object: another OTX IPv4 indicator (8 so far)" width="900"></a><br><sub><em>New TI object: another OTX IPv4 indicator (8 so far)</em></sub></p>

<p align="center"><a href="images/07-ti-object-ip-9.png"><img src="images/07-ti-object-ip-9.png" alt="New TI object: another OTX IPv4 indicator (9 so far)" width="900"></a><br><sub><em>New TI object: another OTX IPv4 indicator (9 so far)</em></sub></p>

</details>

**7. Check the list.** When you have added them all, **Indicators (10)** shows the ten IPv4 addresses, source *Microsoft Sentinel*, confidence 70, tagged `malicious-activity`.

<p align="center"><a href="images/15-ti-indicators-list-10.png"><img src="images/15-ti-indicators-list-10.png" alt="Threat intelligence list: Indicators (10), all IPv4, confidence 70, tagged malicious-activity (URL blurred)" width="900"></a><br><sub><em>Threat intelligence list: Indicators (10), all IPv4, confidence 70, tagged malicious-activity (URL blurred)</em></sub></p>

---

## Part C — Hunt for the indicators in the logs

**8. Match against the honeypot's logon events.** Go to **Advanced hunting** (or Sentinel **Logs**) and run:

```kql
let ti_ips = ThreatIntelIndicators
| where isnotempty(ObservableValue)
| project TargetIP = ObservableValue;
SecurityEvent
| where IpAddress in (ti_ips)
```

`ObservableValue` holds the indicator's IP. The `in` operator keeps only logon events whose source address is on the list. Result with **Last 24 hours**: **0 items**, in both portals.

<p align="center"><a href="images/16-hunting-ti-query-no-results.png"><img src="images/16-hunting-ti-query-no-results.png" alt="Advanced hunting: the TI query against SecurityEvent, 0 items, &quot;No results found in the specified time frame&quot; (tenant ID blurred)" width="900"></a><br><sub><em>Advanced hunting: the TI query against SecurityEvent, 0 items, &quot;No results found in the specified time frame&quot; (tenant ID blurred)</em></sub></p>

<p align="center"><a href="images/17-logs-ti-query-no-results.png"><img src="images/17-logs-ti-query-no-results.png" alt="Sentinel Logs in the Azure portal: the same query, &quot;No results found from the last 24 hours&quot; (account details blurred)" width="900"></a><br><sub><em>Sentinel Logs in the Azure portal: the same query, &quot;No results found from the last 24 hours&quot; (account details blurred)</em></sub></p>

**9. Widen it to other tables.** The same list can be matched against any table that carries IP addresses:

```kql
let ti_ips = ThreatIntelIndicators
| where isnotempty(ObservableValue)
| project TargetIP = ObservableValue;
union SecurityEvent, DeviceNetworkEvents, CommonSecurityLog
| where IpAddress in (ti_ips) or RemoteIP in (ti_ips) or DestinationIP in (ti_ips)
| project TimeGenerated, Type, Computer, Account, IpAddress, RemoteIP, DestinationIP
```

<p align="center"><a href="images/18-hunting-multi-table-query-no-results.png"><img src="images/18-hunting-multi-table-query-no-results.png" alt="Advanced hunting: the multi-table TI query, 0 items (tenant ID blurred)" width="900"></a><br><sub><em>Advanced hunting: the multi-table TI query, 0 items (tenant ID blurred)</em></sub></p>

I saved this query as **TI Multi-Table Cross-Correlation**. It also returned 0 items.

<p align="center"><a href="images/19-hunting-saved-ti-multi-table.png"><img src="images/19-hunting-saved-ti-multi-table.png" alt="The saved query &quot;TI Multi-Table Cross-Correlation&quot;, 0 items" width="640"></a><br><sub><em>The saved query &quot;TI Multi-Table Cross-Correlation&quot;, 0 items</em></sub></p>

**Why zero matches is a believable result.** The indicators are a hand-picked sample of ten addresses from a pulse about *SSH* brute-forcing, the honeypot is a *Windows VM attacked over RDP*, and the window was 24 hours. There was no reason to expect overlap. A real test needs a **positive control** (see [Remediation](#remediation)).

---

## Part D — Automate it as an analytics rule

**10. Create the rule.** Go to **Microsoft Sentinel → Configuration → Analytics → Create → Scheduled query rule**.

<p align="center"><a href="images/20-analytics-create-menu.png"><img src="images/20-analytics-create-menu.png" alt="Analytics: Active rules (1), Create &gt; Scheduled query rule" width="640"></a><br><sub><em>Analytics: Active rules (1), Create &gt; Scheduled query rule</em></sub></p>

**11. General.** Give it a name, severity **Medium**, a MITRE ATT&CK tactic and set the status to **Enabled**.

<p align="center"><a href="images/21-ti-rule-general.png"><img src="images/21-ti-rule-general.png" alt="Analytics rule wizard, General: rule name, severity Medium, MITRE ATT&amp;CK selected, enabled" width="640"></a><br><sub><em>Analytics rule wizard, General: rule name, severity Medium, MITRE ATT&amp;CK selected, enabled</em></sub></p>

**12. Set rule logic.** Paste the query from step 8. Keep the default scheduling and make the rule alert when the query returns more than zero results.

<p align="center"><a href="images/22-ti-rule-query.png"><img src="images/22-ti-rule-query.png" alt="Analytics rule wizard, Set rule logic: the TI query against SecurityEvent" width="640"></a><br><sub><em>Analytics rule wizard, Set rule logic: the TI query against SecurityEvent</em></sub></p>

**13. Check the rule list.** After **Review + create**, **Active rules** shows the TI rule next to the Project 1 rule, both *Scheduled* and *Enabled*.

<p align="center"><a href="images/23-analytics-active-rules-2.png"><img src="images/23-analytics-active-rules-2.png" alt="Analytics Active rules (2): TI Match Alert and Brute Force Alert, both Scheduled, Enabled, Medium" width="640"></a><br><sub><em>Analytics Active rules (2): TI Match Alert and Brute Force Alert, both Scheduled, Enabled, Medium</em></sub></p>

---

## Findings

- Ten OTX brute-force IPs are loaded as Sentinel indicators and can be queried from KQL and from a scheduled rule.
- **No honeypot activity matched them in the window I tested** (0 items in the queries above). I make no claim about detection quality.
- Indicators have an expiry. A feed that is not refreshed turns into stale, noisy data.

## Remediation

**Recommended response when a TI match fires:**

1. Open the incident and identify the matching IP, host and account.
2. Check whether the logon **succeeded** (event 4624) or only failed (4625). A success from a known-bad IP is a priority incident.
3. **Block the IP** at the NSG (the method from [Project 1, Part F](../01-sentinel-honeypot/README.md#part-f--remediate)) and look for the same IP in other tables.
4. If a success occurred, reset the account's credentials and review what ran afterwards (the Project 2 join query and Project 7 endpoint data).

**Testing the detection:**

- **Positive control:** add one IP that really attacked the honeypot (from the Project 1 query results) as an indicator, re-run the query and confirm it matches and that the rule raises an incident. Delete the test indicator afterwards.
- **Keep indicators fresh:** set realistic expiry dates, and in production ingest feeds automatically (for example the *Threat Intelligence - TAXII* connector) instead of typing IPs in by hand.

## Skills shown

Threat-intelligence sourcing and quality judgement · STIX indicators and Sentinel TI objects · KQL (`let`, `in`, `union`) · analytics-rule authoring · interpreting negative results

---

⬅️ [Project 5](../05-entra-id-iam/README.md) · [Main README](../README.md) · ➡️ [Project 7 — Defender for Endpoint](../07-defender-for-endpoint/README.md)
