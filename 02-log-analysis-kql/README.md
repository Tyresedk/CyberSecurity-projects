# Project 2 — Log Analysis & KQL: hunting through the honeypot data

> **Platform:** Microsoft Sentinel / Log Analytics (reuses Project 1) · **Tools:** KQL, Sentinel Logs, Hunting, Azure dashboards

Project 1 produced real Windows security events. This project turns them into answers: who is attacking, which accounts are targeted, when the activity peaks and what ran on the host. The queries are then saved, registered as hunting queries and pinned to a dashboard.

## What this project demonstrates

- Core KQL: `where`, `summarize`, `bin()`, `join`, `sort`, `render timechart`
- Reading Windows security events: **4625** (failed logon), **4624** (successful logon), **4688** (process creation)
- Saving reusable queries, registering **hunting queries** with MITRE tactics and entity mapping
- Presenting results: time charts and a pinned dashboard tile

## Before you start

Reuse the `law-soc-lab` workspace and the data collected in [Project 1](../01-sentinel-honeypot/README.md). Set the **Time range** in Logs wide enough to include the data (I used *Last 24 hours* or *Last 7 days*).

---

## Part A — Write the queries

All queries run in **Sentinel → Logs** against the `SecurityEvent` table.

### Query 1 — Filter: logon activity by user accounts

```kql
SecurityEvent
| where EventID == 4624 or EventID == 4625
| where AccountType == "User"
```

<p align="center"><a href="images/01-kql-4624-4625-user-accounts.png"><img src="images/01-kql-4624-4625-user-accounts.png" alt="Logon events filtered to AccountType == &quot;User&quot;, showing failed logons for ADMIN, USER, BACKUP, SYSTEM and others" width="900"></a><br><sub><em>Logon events filtered to AccountType == &quot;User&quot;, showing failed logons for ADMIN, USER, BACKUP, SYSTEM and others</em></sub></p>

### Query 2 — Aggregate: which accounts are attacked most

```kql
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count() by Account
| sort by FailedAttempts desc
```

<p align="center"><a href="images/02-kql-failed-attempts-by-account.png"><img src="images/02-kql-failed-attempts-by-account.png" alt="Failed attempts per account, sorted descending" width="900"></a><br><sub><em>Failed attempts per account, sorted descending</em></sub></p>

Over the 7-day window I saved this query for, the top targets were `ADMINISTRATOR` (8,803), `ADMIN` (1,756), `USER` (1,755) and `HONEPOT` (1,294). Classic default-account guessing.

### Query 3 — Time-bucketed: logon activity over time

```kql
SecurityEvent
| where EventID == 4624 or EventID == 4625
| summarize count() by bin(TimeGenerated, 1h), EventID
| render timechart
```

<p align="center"><a href="images/03-kql-timechart-4625.png"><img src="images/03-kql-timechart-4625.png" alt="Failed and successful logons per hour as a time chart" width="900"></a><br><sub><em>Failed and successful logons per hour as a time chart</em></sub></p>

> **Chart tip.** `EventID` is a number, so Sentinel plots it as its own line (the blue `EventID` series in the screenshot) instead of splitting `count_` by event type. To get one line per event type, convert it to text first: add `| extend EventID = tostring(EventID)` before the `summarize`.

### Query 4 — Join: failed logons correlated with process creation on the same host

```kql
SecurityEvent
| where EventID == 4625
| project TimeGenerated, Computer, Account
| join kind=inner (
    SecurityEvent
    | where EventID == 4688
    | project TimeGenerated, Computer, NewProcessName
) on Computer
```

<p align="center"><a href="images/04-kql-join-4625-4688-results.png"><img src="images/04-kql-join-4625-4688-results.png" alt="Join of 4625 and 4688 on Computer, with NewProcessName in the result" width="900"></a><br><sub><em>Join of 4625 and 4688 on Computer, with NewProcessName in the result</em></sub></p>

> **Result note.** There is only one host, so every failed logon pairs with every process-creation event and the result hits the 1,000-row display limit. In a real environment, add a time window to the join (for example, only process events within 5 minutes after the failed logon) so the output stays meaningful.

---

## Part B — Save, register and visualize

### Save the queries

For the best queries use **Save → Save as query**, give each a clear name and description, and keep **Resource type: Log Analytics workspaces**.

<p align="center"><a href="images/05-logs-save-menu.png"><img src="images/05-logs-save-menu.png" alt="The Logs Save menu: Save as query, Pin to dashboard and more" width="900"></a><br><sub><em>The Logs Save menu: Save as query, Pin to dashboard and more</em></sub></p>

<p align="center"><a href="images/06-logs-save-as-query.png"><img src="images/06-logs-save-as-query.png" alt="Save as query: description &quot;Failed attempts made on vm-honeypot&quot;, saved to the default query pack" width="900"></a><br><sub><em>Save as query: description &quot;Failed attempts made on vm-honeypot&quot;, saved to the default query pack</em></sub></p>

<p align="center"><a href="images/07-kql-failed-by-account-save-menu.png"><img src="images/07-kql-failed-by-account-save-menu.png" alt="Failed attempts by account over 7 days, Save menu open" width="900"></a><br><sub><em>Failed attempts by account over 7 days, Save menu open</em></sub></p>

<p align="center"><a href="images/08-save-query-failed-logon-by-ip-account.png"><img src="images/08-save-query-failed-logon-by-ip-account.png" alt="Saving it as &quot;Failed Logon Attempts by IP and Account&quot;" width="900"></a><br><sub><em>Saving it as &quot;Failed Logon Attempts by IP and Account&quot;</em></sub></p>

> **Naming note.** The saved name says "by IP and Account", but this query summarizes by `Account` only. Either rename it or add `IpAddress` to the `summarize ... by` clause (that is the Project 1 query).

<p align="center"><a href="images/09-kql-timechart-save-menu.png"><img src="images/09-kql-timechart-save-menu.png" alt="The hourly logon time chart, Save menu open" width="900"></a><br><sub><em>The hourly logon time chart, Save menu open</em></sub></p>

<p align="center"><a href="images/10-save-query-logon-activity-trend.png"><img src="images/10-save-query-logon-activity-trend.png" alt="Saving it as &quot;Logon Activity Trend&quot;" width="900"></a><br><sub><em>Saving it as &quot;Logon Activity Trend&quot;</em></sub></p>

<p align="center"><a href="images/11-kql-join-save-menu.png"><img src="images/11-kql-join-save-menu.png" alt="The 4625 / 4688 join over 7 days, Save menu open" width="900"></a><br><sub><em>The 4625 / 4688 join over 7 days, Save menu open</em></sub></p>

<p align="center"><a href="images/12-save-query-post-logon-process.png"><img src="images/12-save-query-post-logon-process.png" alt="Saving it as &quot;Post-Logon Process Correlation&quot;" width="900"></a><br><sub><em>Saving it as &quot;Post-Logon Process Correlation&quot;</em></sub></p>

### Register hunting queries

In Sentinel go to **Hunting → + New query**. Give the query a name, description, the KQL, the MITRE **tactics and techniques** it relates to, and map entities (Account, Host, Process).

<p align="center"><a href="images/13-sentinel-hunting-queries-list.png"><img src="images/13-sentinel-hunting-queries-list.png" alt="The Sentinel Hunting page" width="900"></a><br><sub><em>The Sentinel Hunting page</em></sub></p>

<p align="center"><a href="images/14-create-hunting-query-tactics.png"><img src="images/14-create-hunting-query-tactics.png" alt="Create hunting query: choosing tactics and techniques, Credential Access / T1110 ticked" width="640"></a><br><sub><em>Create hunting query: choosing tactics and techniques, Credential Access / T1110 ticked</em></sub></p>

<p align="center"><a href="images/15-create-hunting-query-post-logon.png"><img src="images/15-create-hunting-query-post-logon.png" alt="Create hunting query &quot;Post-Logon Process Correlation&quot; with the join query" width="900"></a><br><sub><em>Create hunting query &quot;Post-Logon Process Correlation&quot; with the join query</em></sub></p>

<p align="center"><a href="images/16-create-hunting-query-entity-mapping.png"><img src="images/16-create-hunting-query-entity-mapping.png" alt="Entity mapping for Account, Host and Process" width="900"></a><br><sub><em>Entity mapping for Account, Host and Process</em></sub></p>

The same flow in the Defender portal:

<p align="center"><a href="images/17-defender-hunting-tactics-picker.png"><img src="images/17-defender-hunting-tactics-picker.png" alt="Defender portal: tactics and techniques picker" width="900"></a><br><sub><em>Defender portal: tactics and techniques picker</em></sub></p>

<p align="center"><a href="images/18-defender-hunting-logon-activity-trend.png"><img src="images/18-defender-hunting-logon-activity-trend.png" alt="Defender portal: the &quot;Logon Activity Trend&quot; hunting query with its timechart query" width="900"></a><br><sub><em>Defender portal: the &quot;Logon Activity Trend&quot; hunting query with its timechart query</em></sub></p>

<p align="center"><a href="images/19-defender-hunting-queries-saved.png"><img src="images/19-defender-hunting-queries-saved.png" alt="The Hunting Queries list with my two custom queries (Logon Activity Trend, Post-Logon Process Correlation) at the top" width="900"></a><br><sub><em>The Hunting Queries list with my two custom queries (Logon Activity Trend, Post-Logon Process Correlation) at the top</em></sub></p>

<p align="center"><a href="images/20-defender-hunting-queries-logon-trend.png"><img src="images/20-defender-hunting-queries-logon-trend.png" alt="Logon Activity Trend selected in the Hunting Queries list" width="900"></a><br><sub><em>Logon Activity Trend selected in the Hunting Queries list</em></sub></p>

### Pin a chart to a dashboard

Run a query that returns a chart, then **Save → Pin to Azure dashboard → Create new**. Name it `SOC Lab Overview`. (Pinning is only offered on the Azure-portal Logs page, not in the Defender portal.)

<p align="center"><a href="images/21-logs-pin-to-dashboard-menu.png"><img src="images/21-logs-pin-to-dashboard-menu.png" alt="Chart view with Save → Pin to Azure dashboard" width="900"></a><br><sub><em>Chart view with Save → Pin to Azure dashboard</em></sub></p>

<p align="center"><a href="images/22-pin-to-dashboard-dialog.png"><img src="images/22-pin-to-dashboard-dialog.png" alt="Pin to dashboard: create a new private dashboard named SOC Lab Overview" width="640"></a><br><sub><em>Pin to dashboard: create a new private dashboard named SOC Lab Overview</em></sub></p>

<p align="center"><a href="images/23-azure-dashboard-soc-lab-overview.png"><img src="images/23-azure-dashboard-soc-lab-overview.png" alt="The SOC Lab Overview dashboard with the Log Analytics tile pinned" width="900"></a><br><sub><em>The SOC Lab Overview dashboard with the Log Analytics tile pinned</em></sub></p>

---

## Findings

- The activity is dominated by default and generic account names (`ADMINISTRATOR`, `ADMIN`, `USER`, `BACKUP`, `SYSTEM`), which is what automated RDP password spraying looks like.
- Failed-logon volume is bursty rather than steady, so a single hourly threshold (as used in Project 1) catches the bursts.
- The correlation query shows how to tie authentication events to what ran on the host afterwards; it needs a time window to be useful at scale.

## Remediation: what to do with these findings

These are the response actions the data supports. The first is implemented in Project 1; the others are recommendations.

1. **Block the top attacking IPs** at the NSG (done in [Project 1](../01-sentinel-honeypot/README.md#part-f--remediate)).
2. **Stop exposing RDP to the internet** on real systems: restrict the NSG source, or use Azure Bastion or just-in-time VM access.
3. **Harden accounts:** rename or disable the built-in `Administrator`, and set an account lockout policy so password spraying locks out instead of retrying forever.
4. **Promote the hunting queries to analytics rules** (they are already saved with MITRE mappings) so the detection is automatic, not manual.

## Skills shown

KQL (filter, aggregate, bucket, join, render) · Windows event-ID knowledge · hunting-query authoring with MITRE mapping · dashboards

---

⬅️ [Project 1](../01-sentinel-honeypot/README.md) · [Main README](../README.md) · ➡️ [Project 3 — SOAR playbook](../03-soar-playbook/README.md)
