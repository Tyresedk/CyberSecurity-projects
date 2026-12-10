# Project 8 — Splunk SIEM: forward Windows logs, search, build a dashboard and an alert

> **Platform:** local lab in VirtualBox (Splunk Enterprise on Ubuntu + Splunk Universal Forwarder on Windows 10), no cloud cost

Splunk is the other big SIEM besides Sentinel. This project builds one from scratch on your own machine: a Splunk server, a Windows machine that ships its event logs to it, then searches, a dashboard and an alert on failed logons.

## What this demonstrates

- Standing up a SIEM: **Splunk Enterprise** with a **receiving port** (9997)
- Installing and configuring the **Universal Forwarder** and `inputs.conf` on Windows
- Verifying a log pipeline end to end (service, forward-server list, network test, first search)
- **SPL** searches on Windows event IDs **4625** (failed logon) and **4688** (process creation)
- A **classic dashboard** with three panels and a **saved alert**

## Architecture

```mermaid
flowchart LR
    subgraph W["Windows 10 VM (vm-target-win)"]
        L["Security and System<br/>event logs"] --> F["Splunk Universal<br/>Forwarder"]
    end
    subgraph U["Ubuntu VM (192.168.18.101)"]
        R["Splunk Enterprise<br/>receiving port 9997"] --> X["Search, dashboard<br/>and alert (web UI :8000)"]
    end
    F -- "TCP 9997" --> R
```

## Before you start

- **VirtualBox** with two VMs on the same NAT Network: an **Ubuntu Server** VM for Splunk (mine is at `192.168.18.101`) and a **Windows 10** VM as the log source.
- Install Splunk Enterprise on the Ubuntu VM (`sudo dpkg -i splunk*.deb`, then `sudo /opt/splunk/bin/splunk start --accept-license` and set an admin password). My version is **Splunk 10.6.0.5**.
- License note: Enterprise converts to **Splunk Free** after the trial. Check the license terms, because Splunk Free does not include alerting, so build the alert while the Enterprise trial is active.
- The IP addresses here are private lab addresses and are safe to show.

---

## Part A — Open the receiving port on Splunk

**1. Configure receiving.** In the Splunk web UI go to **Settings → Forwarding and receiving → Configure receiving**.

<p align="center"><a href="images/01-splunk-forwarding-and-receiving.png"><img src="images/01-splunk-forwarding-and-receiving.png" alt="Splunk Settings &gt; Forwarding and receiving &gt; Configure receiving" width="900"></a><br><sub><em>Splunk Settings &gt; Forwarding and receiving &gt; Configure receiving</em></sub></p>

**2. Add the port.** **New Receiving Port** → listen on **9997** → Save.

<p align="center"><a href="images/02-splunk-new-receiving-port-9997.png"><img src="images/02-splunk-new-receiving-port-9997.png" alt="Add new receiving port: Listen on this port 9997" width="900"></a><br><sub><em>Add new receiving port: Listen on this port 9997</em></sub></p>

<p align="center"><a href="images/03-splunk-receiving-port-enabled.png"><img src="images/03-splunk-receiving-port-enabled.png" alt="Receive data: port 9997 shown as Enabled" width="900"></a><br><sub><em>Receive data: port 9997 shown as Enabled</em></sub></p>

---

## Part B — Install and configure the forwarder (Windows)

**3. Run the Universal Forwarder installer** on the Windows VM. The **Deployment Server** page is a different service (port 8089, not your 9997 indexer), so **leave it blank**. On the **Receiving Indexer** page enter the Splunk server's address and `9997`.

<p align="center"><a href="images/04-uf-installer-deployment-server.png"><img src="images/04-uf-installer-deployment-server.png" alt="Universal Forwarder installer: Deployment Server page left blank" width="640"></a><br><sub><em>Universal Forwarder installer: Deployment Server page left blank</em></sub></p>

<p align="center"><a href="images/05-uf-installer-receiving-indexer.png"><img src="images/05-uf-installer-receiving-indexer.png" alt="Universal Forwarder installer: Receiving Indexer 192.168.18.101, port 9997" width="640"></a><br><sub><em>Universal Forwarder installer: Receiving Indexer 192.168.18.101, port 9997</em></sub></p>

**4. Tell it which logs to send.** Create or edit `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`:

```ini
[WinEventLog://Security]
disabled = false

[WinEventLog://System]
disabled = false
```

<p align="center"><a href="images/06-inputs-conf-location.png"><img src="images/06-inputs-conf-location.png" alt="File Explorer: SplunkUniversalForwarder\etc\system\local with inputs.conf" width="640"></a><br><sub><em>File Explorer: SplunkUniversalForwarder\etc\system\local with inputs.conf</em></sub></p>

<p align="center"><a href="images/07-inputs-conf-notepad.png"><img src="images/07-inputs-conf-notepad.png" alt="inputs.conf in Notepad: the Security and System stanzas enabled" width="640"></a><br><sub><em>inputs.conf in Notepad: the Security and System stanzas enabled</em></sub></p>

**5. Restart the forwarder.** Open **Services**, find **SplunkForwarder** and choose **Restart** (or run `splunk.exe restart`).

<p align="center"><a href="images/08-windows-services-splunkforwarder.png"><img src="images/08-windows-services-splunkforwarder.png" alt="Windows Services: the SplunkForwarder service, Restart" width="640"></a><br><sub><em>Windows Services: the SplunkForwarder service, Restart</em></sub></p>

---

## Part C — Verify the pipeline

Check each hop, so you know *where* it broke if something does.

**6. Is the forwarder pointed at Splunk?** In an elevated PowerShell, from the forwarder's `bin` folder:

```powershell
.\splunk.exe list forward-server
```

It should list `192.168.18.101:9997` under **Active forwards**.

<p align="center"><a href="images/09-uf-list-forward-server.png"><img src="images/09-uf-list-forward-server.png" alt="PowerShell: splunk.exe list forward-server showing the active forward to 192.168.18.101:9997" width="640"></a><br><sub><em>PowerShell: splunk.exe list forward-server showing the active forward to 192.168.18.101:9997</em></sub></p>

**7. Is the port reachable?** From Windows:

```powershell
Test-NetConnection 192.168.18.101 -Port 9997
```

`TcpTestSucceeded : True` means the network path is fine.

<p align="center"><a href="images/10-test-netconnection-9997.png"><img src="images/10-test-netconnection-9997.png" alt="PowerShell Test-NetConnection to 192.168.18.101 port 9997: TcpTestSucceeded True" width="640"></a><br><sub><em>PowerShell Test-NetConnection to 192.168.18.101 port 9997: TcpTestSucceeded True</em></sub></p>

**8. Is Splunk listening?** On the Ubuntu VM, `ifconfig` confirms the address and a listening-ports check shows 9997.

<p align="center"><a href="images/11-splunk-server-ifconfig-ss.png"><img src="images/11-splunk-server-ifconfig-ss.png" alt="Ubuntu VM terminal: ifconfig showing 192.168.18.101 and port 9997 listening" width="640"></a><br><sub><em>Ubuntu VM terminal: ifconfig showing 192.168.18.101 and port 9997 listening</em></sub></p>

**9. Open the web UI** at `http://<splunk-ip>:8000` and sign in.

<p align="center"><a href="images/12-splunk-login-page.png"><img src="images/12-splunk-login-page.png" alt="Splunk Enterprise login page at http://192.168.18.101:8000" width="640"></a><br><sub><em>Splunk Enterprise login page at http://192.168.18.101:8000</em></sub></p>

**10. Confirm data is arriving** with a first search in **Search & Reporting**:

```spl
index=* | head 10
```

Ten events come back from the Windows host (the Windows *About* page beside it shows the machine name; its device and product IDs are blurred).

<p align="center"><a href="images/13-splunk-search-index-head.png"><img src="images/13-splunk-search-index-head.png" alt="Splunk Search: index=* | head 10 returns Windows Security events, with the Windows About page beside it (device IDs blurred)" width="900"></a><br><sub><em>Splunk Search: index=* | head 10 returns Windows Security events, with the Windows About page beside it (device IDs blurred)</em></sub></p>

---

## Part D — Search

First generate something to find: on the Windows VM sign in with a wrong password a few times. (In my run the failed logons were for the account `Admin`.) Wait a minute for the events to reach Splunk.

**11. Failed logons by account:**

```spl
index=* EventCode=4625 | stats count by Account_Name
```

The search matched **1 event** and the table shows `Admin` with a count of 2.

<p align="center"><a href="images/14-splunk-search-4625-stats.png"><img src="images/14-splunk-search-4625-stats.png" alt="Splunk Search: EventCode=4625 | stats count by Account_Name, 1 event, Admin" width="900"></a><br><sub><em>Splunk Search: EventCode=4625 | stats count by Account_Name, 1 event, Admin</em></sub></p>

**12. Process creation (4688):**

```spl
index=* EventCode=4688 | table _time, New_Process_Name, Account_Name
```

**56 events**, one row per process that started on the host.

<p align="center"><a href="images/15-splunk-search-4688-table.png"><img src="images/15-splunk-search-4688-table.png" alt="Splunk Search: EventCode=4688 | table _time, New_Process_Name, Account_Name, 56 events" width="900"></a><br><sub><em>Splunk Search: EventCode=4688 | table _time, New_Process_Name, Account_Name, 56 events</em></sub></p>

> I used `index=*` to keep the lab simple. In production search a named index, because `index=*` is slow and noisy.

---

## Part E — Dashboard: `SOC Overview`

The dashboard has three panels, each saved from a search with **Save As → Dashboard Panel**.

**Panel 1 — failed logons over time (line chart).**

```spl
index=* EventCode=4625 | timechart span=1h count
```

<p align="center"><a href="images/16-splunk-search-4625-timechart.png"><img src="images/16-splunk-search-4625-timechart.png" alt="Splunk Search: EventCode=4625 | timechart span=1h count, Save As menu open" width="900"></a><br><sub><em>Splunk Search: EventCode=4625 | timechart span=1h count, Save As menu open</em></sub></p>

Save it to a **New Dashboard** called `SOC Overview` (type *Classic Dashboards*) with the panel title `Failed logons over time`.

<p align="center"><a href="images/17-splunk-save-panel-new-dashboard.png"><img src="images/17-splunk-save-panel-new-dashboard.png" alt="Save Panel to New Dashboard: SOC Overview, Classic Dashboards, panel title Failed logons over time" width="900"></a><br><sub><em>Save Panel to New Dashboard: SOC Overview, Classic Dashboards, panel title Failed logons over time</em></sub></p>

<p align="center"><a href="images/18-splunk-dashboard-edit-first-panel.png"><img src="images/18-splunk-dashboard-edit-first-panel.png" alt="Edit Dashboard SOC Overview: the Failed logons over time panel, a single spike" width="900"></a><br><sub><em>Edit Dashboard SOC Overview: the Failed logons over time panel, a single spike</em></sub></p>

**Panel 2 — failed logons by account (bar chart).**

```spl
index=* EventCode=4625 | stats count by Account_Name | sort -count
```

<p align="center"><a href="images/19-splunk-search-4625-stats-save-as.png"><img src="images/19-splunk-search-4625-stats-save-as.png" alt="Splunk Search: failed logons by Account_Name sorted by count, Save As menu open" width="900"></a><br><sub><em>Splunk Search: failed logons by Account_Name sorted by count, Save As menu open</em></sub></p>

Save it to the **Existing Dashboard** `SOC Overview` with the panel title `Top source accounts`.

<p align="center"><a href="images/20-splunk-save-panel-top-source-accounts.png"><img src="images/20-splunk-save-panel-top-source-accounts.png" alt="Save Panel to Existing Dashboard: SOC Overview, panel Top source accounts" width="900"></a><br><sub><em>Save Panel to Existing Dashboard: SOC Overview, panel Top source accounts</em></sub></p>

<p align="center"><a href="images/21-splunk-dashboard-top-source-accounts.png"><img src="images/21-splunk-dashboard-top-source-accounts.png" alt="Dashboard edit view: Top source accounts as a bar chart, one account (Admin)" width="900"></a><br><sub><em>Dashboard edit view: Top source accounts as a bar chart, one account (Admin)</em></sub></p>

**Panel 3 — top 10 accounts (table).**

```spl
index=* EventCode=4625 | stats count by Account_Name | sort -count | head 10
```

<p align="center"><a href="images/22-splunk-search-top-accounts-save-as.png"><img src="images/22-splunk-search-top-accounts-save-as.png" alt="Splunk Search: stats count by Account_Name | sort -count | head 10, Save As menu open" width="900"></a><br><sub><em>Splunk Search: stats count by Account_Name | sort -count | head 10, Save As menu open</em></sub></p>

<p align="center"><a href="images/23-splunk-save-panel-top-targeted-accounts.png"><img src="images/23-splunk-save-panel-top-targeted-accounts.png" alt="Save Panel to Existing Dashboard: SOC Overview, panel Top targeted accounts" width="900"></a><br><sub><em>Save Panel to Existing Dashboard: SOC Overview, panel Top targeted accounts</em></sub></p>

**All three panels together** (Chart type: *Table* for the third):

<p align="center"><a href="images/24-splunk-dashboard-three-panels.png"><img src="images/24-splunk-dashboard-three-panels.png" alt="Dashboard edit view: Top source accounts chart and Top targeted accounts table" width="900"></a><br><sub><em>Dashboard edit view: Top source accounts chart and Top targeted accounts table</em></sub></p>

**View it** with **Save** and leave edit mode. The gear menu → **Searches, reports, and alerts** is where saved searches and alerts live.

<p align="center"><a href="images/25-splunk-dashboard-view-settings-menu.png"><img src="images/25-splunk-dashboard-view-settings-menu.png" alt="SOC Overview in view mode with the gear menu open on Searches, reports, and alerts" width="900"></a><br><sub><em>SOC Overview in view mode with the gear menu open on Searches, reports, and alerts</em></sub></p>

---

## Part F — Alert: `Failed Logon Spike`

**13. Start from the raw events.** Run the plain event search (no `stats`, so "Number of Results" counts failed logons, not accounts) and choose **Save As → Alert**:

```spl
index=* EventCode=4625
```

<p align="center"><a href="images/26-splunk-search-4625-event-save-as-alert.png"><img src="images/26-splunk-search-4625-event-save-as-alert.png" alt="Splunk Search: EventCode=4625 raw event (&quot;An account failed to log on&quot;), Save As &gt; Alert" width="900"></a><br><sub><em>Splunk Search: EventCode=4625 raw event (&quot;An account failed to log on&quot;), Save As &gt; Alert</em></sub></p>

**14. Configure it.** Settings:

- **Title:** `Failed Logon Spike`
- **Alert type:** Scheduled → **Run on Cron Schedule**, cron `*/5 * * * *`, **Time range:** Last 15 minutes
- **Trigger alert when:** Number of Results **is greater than 10**, **Once**
- **Trigger action:** **Add to Triggered Alerts**, severity **Medium**

A threshold of 0 is not a spike detector, because it fires on every single failed logon.

<p align="center"><a href="images/27-splunk-save-as-alert-settings.png"><img src="images/27-splunk-save-as-alert-settings.png" alt="Save As Alert, Settings: title Failed Logon Spike, Scheduled, Run on Cron Schedule, Last 15 minutes, cron */5" width="900"></a><br><sub><em>Save As Alert, Settings: title Failed Logon Spike, Scheduled, Run on Cron Schedule, Last 15 minutes, cron */5</em></sub></p>

<p align="center"><a href="images/28-splunk-save-as-alert-trigger.png"><img src="images/28-splunk-save-as-alert-trigger.png" alt="Save As Alert, Trigger Conditions: Number of Results greater than 10, Once, Add to Triggered Alerts, severity Medium" width="900"></a><br><sub><em>Save As Alert, Trigger Conditions: Number of Results greater than 10, Once, Add to Triggered Alerts, severity Medium</em></sub></p>

**15. Check the saved alert.** The alert page shows the type, the trigger condition and a **Trigger History**. Two saved versions, as I captured them:

*Real-time, per-result:* **Alert Type: Real-time**, **Trigger Condition: Per-Result**, with 10 triggers between 14:48:39 and 14:50:18 on 10 Oct 2026.

<p align="center"><a href="images/29-splunk-alert-realtime-trigger-history.png"><img src="images/29-splunk-alert-realtime-trigger-history.png" alt="Failed Logon Spike alert page: Real-time, Per-Result, Trigger History with 10 entries" width="900"></a><br><sub><em>Failed Logon Spike alert page: Real-time, Per-Result, Trigger History with 10 entries</em></sub></p>

*Scheduled, threshold of zero:* **Alert Type: Scheduled (cron)**, **Trigger Condition: Number of Results is > 0**, with 7 entries in the Trigger History.

<p align="center"><a href="images/30-splunk-alert-scheduled-trigger-history.png"><img src="images/30-splunk-alert-scheduled-trigger-history.png" alt="Failed Logon Spike alert page: Scheduled, Number of Results &gt; 0, Trigger History" width="900"></a><br><sub><em>Failed Logon Spike alert page: Scheduled, Number of Results &gt; 0, Trigger History</em></sub></p>

---

## Findings

- Windows Security and System logs reach Splunk, and the search and process-creation (4688) data is searchable.
- At the time I built the dashboard the index held only **1 failed-logon event**, so the panels show a single spike and one account.
- The `Failed Logon Spike` alert's Trigger History shows entries for both saved versions.

## Remediation

Splunk **detects and reports**; it blocks nothing. The fix happens on the host, and you prove it with a second search. **Recommended response:**

1. **Triage the alert.** In **Activity → Triggered Alerts** open **View results** on the latest `Failed Logon Spike` entry and note the targeted account and the time.
2. **Contain with an account lockout policy.** On the Windows VM open `secpol.msc` → **Account Policies → Account Lockout Policy**, set **Account lockout threshold** to `5` invalid attempts and **Account lockout duration** to `15` minutes (accept Windows' offer for the reset-counter value).
3. **Verify.** Sign out and enter a wrong password 6 times, then search Splunk for the lockout event: `index=* EventCode=4740` (a user account was locked out). It should appear right after the failed logons.
4. **Write a three-line ticket note:** what fired, what you found, what you changed (lockout after 5 attempts for 15 minutes) and how you verified it (the 4740 event).

## Skills shown

SIEM deployment (Splunk Enterprise + Universal Forwarder) · log-pipeline verification · SPL (`stats`, `timechart`, `table`, `sort`, `head`) · Windows event IDs 4625 and 4688 · dashboards and alerting

---

⬅️ [Project 7](../07-defender-for-endpoint/README.md) · [Main README](../README.md)
