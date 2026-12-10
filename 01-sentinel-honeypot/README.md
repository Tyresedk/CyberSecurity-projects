# Project 1 — Sentinel Honeypot: detect and respond to RDP brute-force attacks

> **Platform:** Microsoft Azure (30-day free trial) · **Tools:** Azure VM, Log Analytics, Microsoft Sentinel, KQL, Network Security Groups

An internet-facing Windows VM with RDP deliberately exposed collects real attack traffic. Windows security events flow into Microsoft Sentinel, a scheduled analytics rule turns the brute-force pattern into incidents, and I triage one incident and **remediate** it by blocking the attacker at the network layer.

## What this project demonstrates

- Building a log pipeline end to end: VM → Azure Monitor Agent → Data Collection Rule → Log Analytics → Sentinel
- Writing KQL against `SecurityEvent` (Event ID 4625, failed logon) to find the top attacking IPs and accounts
- Creating a scheduled **analytics rule** mapped to MITRE ATT&CK *Credential Access / T1110 Brute Force*
- **Incident triage** in Sentinel / Defender: review, classify, comment, resolve
- **Remediation**: an NSG deny rule, including why rule *priority* matters

## Architecture

```mermaid
flowchart LR
    A["Internet attackers<br/>(RDP 3389 brute force)"] --> B["vm-honeypot<br/>Windows 11 Pro<br/>NSG: RDP open to Any"]
    B -->|Security events 4625| C["Azure Monitor Agent<br/>+ Data Collection Rule"]
    C --> D["Log Analytics workspace<br/>law-soc-lab"]
    D --> E["Microsoft Sentinel<br/>Brute Force Alert rule"]
    E --> F["Incident"]
    F -->|"Triage + resolve"| G["NSG Deny rule<br/>(priority 100)"]
    G -.blocks.-> A
```

> **Naming note:** in my screenshots the VM is named `vm-honepot` (a typo I kept rather than rebuild). If you follow along, name yours `vm-honeypot`.

---

## Part A — Build the honeypot VM

**1. Open the Virtual machines blade.** In the Azure portal search bar type `Virtual machines`.

<p align="center"><a href="images/05-portal-search-virtual-machines.png"><img src="images/05-portal-search-virtual-machines.png" alt="Searching &quot;virtual machines&quot; in the Azure portal" width="640"></a><br><sub><em>Searching &quot;virtual machines&quot; in the Azure portal</em></sub></p>

<p align="center"><a href="images/06-vm-list-empty.png"><img src="images/06-vm-list-empty.png" alt="The Virtual machines page, empty at the start" width="640"></a><br><sub><em>The Virtual machines page, empty at the start</em></sub></p>

**2. Start the wizard.** Select **+ Create → Azure virtual machine**.

<p align="center"><a href="images/07-create-vm-menu.png"><img src="images/07-create-vm-menu.png" alt="The Create menu on the Virtual machines page" width="640"></a><br><sub><em>The Create menu on the Virtual machines page</em></sub></p>

**3. Fill in the Basics tab.**

- Resource group: `rg-soc-lab` (create it first if you have not; every lab resource goes in it, which makes tear-down one click)
- Virtual machine name: `vm-honeypot`
- Region: *(Africa) South Africa North*
- Image: **Windows 11 Pro** (x64 Gen2)
- Size: a small, low-cost size. I used `Standard_B2ats_v2` (2 vCPU, 1 GiB, about $8.91/month in my region)
- Set an administrator username and a strong password and write it down

<p align="center"><a href="images/08-create-vm-basics.png"><img src="images/08-create-vm-basics.png" alt="Create a virtual machine, Basics tab: name, region, image and size" width="900"></a><br><sub><em>Create a virtual machine, Basics tab: name, region, image and size</em></sub></p>

**4. Expose RDP on purpose.** Under *Inbound port rules* choose **Allow selected ports** and tick **RDP (3389)**. Azure warns that this allows all IP addresses. That is exactly what makes it a honeypot.

<p align="center"><a href="images/09-vm-inbound-port-rdp.png"><img src="images/09-vm-inbound-port-rdp.png" alt="Inbound port rule: RDP (3389) allowed, with Azure&#x27;s &quot;allows all IP addresses&quot; warning" width="900"></a><br><sub><em>Inbound port rule: RDP (3389) allowed, with Azure&#x27;s &quot;allows all IP addresses&quot; warning</em></sub></p>

**5. Review + create → Create.** Wait 2–5 minutes for the deployment to finish.

<p align="center"><a href="images/10-vm-deployment-complete.png"><img src="images/10-vm-deployment-complete.png" alt="Deployment complete: VM, network interface, NSG, public IP and disk" width="640"></a><br><sub><em>Deployment complete: VM, network interface, NSG, public IP and disk</em></sub></p>

**6. Note the public IP.** Open the VM's **Overview** page and note the public IP address. (The IP is blurred in my screenshots.)

<p align="center"><a href="images/11-vm-deployment-public-ip.png"><img src="images/11-vm-deployment-public-ip.png" alt="The VM&#x27;s public IP address on the deployment page (blurred)" width="640"></a><br><sub><em>The VM&#x27;s public IP address on the deployment page (blurred)</em></sub></p>

**7. Check the Network Security Group.** Go to **Networking → Network settings** and confirm an inbound rule allows RDP (3389) from **Any** source.

<p align="center"><a href="images/12-nsg-add-rdp-rule.png"><img src="images/12-nsg-add-rdp-rule.png" alt="Adding the inbound port rule for RDP (Allow)" width="900"></a><br><sub><em>Adding the inbound port rule for RDP (Allow)</em></sub></p>

<p align="center"><a href="images/13-nsg-rules-list.png"><img src="images/13-nsg-rules-list.png" alt="The NSG inbound rules list with the RDP rule" width="900"></a><br><sub><em>The NSG inbound rules list with the RDP rule</em></sub></p>

---

## Part B — Connect Log Analytics and Microsoft Sentinel

**8. Create the Log Analytics workspace.** Search `Log Analytics workspaces` → **+ Create**. Resource group `rg-soc-lab`, name `law-soc-lab`, same region as the VM.

<p align="center"><a href="images/14-search-log-analytics.png"><img src="images/14-search-log-analytics.png" alt="Searching for Log Analytics workspace" width="640"></a><br><sub><em>Searching for Log Analytics workspace</em></sub></p>

<p align="center"><a href="images/15-log-analytics-empty.png"><img src="images/15-log-analytics-empty.png" alt="The Log Analytics workspaces page before creating one" width="640"></a><br><sub><em>The Log Analytics workspaces page before creating one</em></sub></p>

<p align="center"><a href="images/16-create-law-basics.png"><img src="images/16-create-law-basics.png" alt="Create Log Analytics workspace: resource group, name and region" width="640"></a><br><sub><em>Create Log Analytics workspace: resource group, name and region</em></sub></p>

<p align="center"><a href="images/17-create-law-review.png"><img src="images/17-create-law-review.png" alt="Review + create for law-soc-lab" width="640"></a><br><sub><em>Review + create for law-soc-lab</em></sub></p>

<p align="center"><a href="images/18-law-deployment-complete.png"><img src="images/18-law-deployment-complete.png" alt="Workspace deployment complete" width="640"></a><br><sub><em>Workspace deployment complete</em></sub></p>

**9. Add Microsoft Sentinel to the workspace.** Search `Microsoft Sentinel` → **+ Create**, select `law-soc-lab` and click **Add**.

<p align="center"><a href="images/19-search-sentinel.png"><img src="images/19-search-sentinel.png" alt="Searching for Microsoft Sentinel" width="640"></a><br><sub><em>Searching for Microsoft Sentinel</em></sub></p>

<p align="center"><a href="images/20-sentinel-empty.png"><img src="images/20-sentinel-empty.png" alt="Microsoft Sentinel page with no workspaces yet" width="640"></a><br><sub><em>Microsoft Sentinel page with no workspaces yet</em></sub></p>

<p align="center"><a href="images/21-add-sentinel-to-workspace.png"><img src="images/21-add-sentinel-to-workspace.png" alt="Adding Microsoft Sentinel to the law-soc-lab workspace" width="640"></a><br><sub><em>Adding Microsoft Sentinel to the law-soc-lab workspace</em></sub></p>

**10. Install the Windows Security Events connector.** In Sentinel open the **Content hub**, install **Windows Security Events**, then open the **Windows Security Events via AMA** connector page.

<p align="center"><a href="images/22-content-hub-windows-security-events.png"><img src="images/22-content-hub-windows-security-events.png" alt="Content hub: the Windows Security Events solution" width="640"></a><br><sub><em>Content hub: the Windows Security Events solution</em></sub></p>

<p align="center"><a href="images/23-content-hub-installed.png"><img src="images/23-content-hub-installed.png" alt="Solution installed, Open connector page" width="640"></a><br><sub><em>Solution installed, Open connector page</em></sub></p>

<p align="center"><a href="images/24-connector-ama-create-dcr.png"><img src="images/24-connector-ama-create-dcr.png" alt="The Windows Security Events via AMA connector page with Create data collection rule" width="640"></a><br><sub><em>The Windows Security Events via AMA connector page with Create data collection rule</em></sub></p>

**11. Create the Data Collection Rule (DCR).** The DCR tells the Azure Monitor Agent *which VM* to collect from and *which events* to send.

- Name: `dcr-honeypot-security-events`, resource group `rg-soc-lab`
- **Resources:** select the honeypot VM. This installs the Azure Monitor Agent on it automatically
- **Collect:** choose **All Security Events**
- **Review + create → Create**

<p align="center"><a href="images/25-dcr-basics.png"><img src="images/25-dcr-basics.png" alt="DCR Basics: rule name and resource group" width="640"></a><br><sub><em>DCR Basics: rule name and resource group</em></sub></p>

<p align="center"><a href="images/26-dcr-resources-select-vm.png"><img src="images/26-dcr-resources-select-vm.png" alt="DCR Resources: the honeypot VM selected" width="640"></a><br><sub><em>DCR Resources: the honeypot VM selected</em></sub></p>

<p align="center"><a href="images/27-dcr-collect-all-events.png"><img src="images/27-dcr-collect-all-events.png" alt="DCR Collect: All Security Events" width="640"></a><br><sub><em>DCR Collect: All Security Events</em></sub></p>

<p align="center"><a href="images/28-dcr-review-validation-passed.png"><img src="images/28-dcr-review-validation-passed.png" alt="DCR Review + create: validation passed" width="640"></a><br><sub><em>DCR Review + create: validation passed</em></sub></p>

<p align="center"><a href="images/29-dcr-creation-in-progress.png"><img src="images/29-dcr-creation-in-progress.png" alt="DCR creation in progress" width="640"></a><br><sub><em>DCR creation in progress</em></sub></p>

**12. Confirm data is flowing.** Wait 10–15 minutes, then in Sentinel → **Logs** run:

```kql
SecurityEvent
| take 10
```

You should see rows once the agent starts reporting. Then leave the VM running for 48–72 hours, untouched, to collect internet noise.

---

## Part C — Collect and analyze the attacks

**13. Find the top attackers.** Count failed logons (Event ID 4625) by source IP and account:

```kql
SecurityEvent
| where EventID == 4625
| summarize AttemptCount = count() by IpAddress, Account
| sort by AttemptCount desc
```

<p align="center"><a href="images/30-kql-failed-logons-by-ip-account.png"><img src="images/30-kql-failed-logons-by-ip-account.png" alt="KQL for failed logons by IP and account, with the result table" width="900"></a><br><sub><em>KQL for failed logons by IP and account, with the result table</em></sub></p>

**14. Chart the attacks over time.**

```kql
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by bin(TimeGenerated, 1h)
| render timechart
```

<p align="center"><a href="images/31-kql-failed-logons-timechart.png"><img src="images/31-kql-failed-logons-timechart.png" alt="Failed logons per hour as a time chart" width="900"></a><br><sub><em>Failed logons per hour as a time chart</em></sub></p>

**15. Build a workbook.** Go to **Threat management → Workbooks → + New**, add a Logs query using the summarize-by-IP query, set the visualization to **Bar chart**, and save it as `Honeypot Attack Overview` in `law-soc-lab`.

<p align="center"><a href="images/32-workbooks-blank.png"><img src="images/32-workbooks-blank.png" alt="Workbooks page, no workbooks yet" width="640"></a><br><sub><em>Workbooks page, no workbooks yet</em></sub></p>

<p align="center"><a href="images/33-workbook-default-chart.png"><img src="images/33-workbook-default-chart.png" alt="A new workbook with its default chart" width="827"></a><br><sub><em>A new workbook with its default chart</em></sub></p>

<p align="center"><a href="images/34-workbook-query-editor.png"><img src="images/34-workbook-query-editor.png" alt="Workbook query editor with the failed-logon query" width="900"></a><br><sub><em>Workbook query editor with the failed-logon query</em></sub></p>

<p align="center"><a href="images/35-workbook-bar-chart-setup.png"><img src="images/35-workbook-bar-chart-setup.png" alt="The query shown as a bar chart" width="640"></a><br><sub><em>The query shown as a bar chart</em></sub></p>

<p align="center"><a href="images/36-workbook-done-editing.png"><img src="images/36-workbook-done-editing.png" alt="Done editing: the workbook with the top attacker IPs" width="640"></a><br><sub><em>Done editing: the workbook with the top attacker IPs</em></sub></p>

<p align="center"><a href="images/37-workbook-save-dialog.png"><img src="images/37-workbook-save-dialog.png" alt="Saving the workbook as Honeypot Attack Overview" width="640"></a><br><sub><em>Saving the workbook as Honeypot Attack Overview</em></sub></p>

<details>
<summary>Two more workbook editing screenshots</summary>

<p align="center"><a href="images/01-workbook-rename-overview.png"><img src="images/01-workbook-rename-overview.png" alt="Workbook step titled Honeypot Attack Overview, bar chart of attacker IPs" width="640"></a><br><sub><em>Workbook step titled Honeypot Attack Overview, bar chart of attacker IPs</em></sub></p>

<p align="center"><a href="images/02-workbook-new-view.png"><img src="images/02-workbook-new-view.png" alt="New workbook page showing the bar chart" width="640"></a><br><sub><em>New workbook page showing the bar chart</em></sub></p>

</details>

**What the data showed.** In the chart, `80.94.95.83` is far ahead of every other source with about **31.5K failed logon attempts**; the next IPs are in the low hundreds or less.

---

## Part D — Turn the pattern into a detection (analytics rule)

**16. Create the rule.** In Sentinel go to **Configuration → Analytics → + Create → Scheduled query rule**.

<p align="center"><a href="images/38-analytics-create-scheduled-rule.png"><img src="images/38-analytics-create-scheduled-rule.png" alt="Analytics page, Create → Scheduled query rule" width="640"></a><br><sub><em>Analytics page, Create → Scheduled query rule</em></sub></p>

**17. General tab.** Name: `Brute Force Alert`. Severity: Medium. MITRE ATT&CK: **Credential Access → T1110 Brute Force**. Status: Enabled.

<p align="center"><a href="images/39-rule-wizard-general.png"><img src="images/39-rule-wizard-general.png" alt="Analytics rule wizard, General tab" width="640"></a><br><sub><em>Analytics rule wizard, General tab</em></sub></p>

<p align="center"><a href="images/40-analytics-mitre-credential-access.png"><img src="images/40-analytics-mitre-credential-access.png" alt="MITRE ATT&amp;CK picker with Credential Access / T1110 Brute Force ticked" width="640"></a><br><sub><em>MITRE ATT&amp;CK picker with Credential Access / T1110 Brute Force ticked</em></sub></p>

**18. Set rule logic.** Use the failed-logon query with a threshold, so only IP/account pairs with more than 20 failures are returned:

```kql
SecurityEvent
| where EventID == 4625
| summarize AttemptCount = count() by IpAddress, Account
| where AttemptCount > 20
```

<p align="center"><a href="images/41-rule-wizard-query.png"><img src="images/41-rule-wizard-query.png" alt="The rule query in the Set rule logic step" width="900"></a><br><sub><em>The rule query in the Set rule logic step</em></sub></p>

**19. Query scheduling and alert threshold.** Run the query every **1 hour**, look back **1 hour**, and generate an alert when the number of results is **greater than 0**.

<p align="center"><a href="images/42-rule-wizard-scheduling.png"><img src="images/42-rule-wizard-scheduling.png" alt="Query scheduling: every 1 hour, look back 1 hour" width="900"></a><br><sub><em>Query scheduling: every 1 hour, look back 1 hour</em></sub></p>

<p align="center"><a href="images/43-rule-wizard-threshold.png"><img src="images/43-rule-wizard-threshold.png" alt="Alert threshold and event grouping" width="900"></a><br><sub><em>Alert threshold and event grouping</em></sub></p>

<p align="center"><a href="images/44-rule-wizard-results-simulation.png"><img src="images/44-rule-wizard-results-simulation.png" alt="Results simulation panel under Set rule logic" width="640"></a><br><sub><em>Results simulation panel under Set rule logic</em></sub></p>

**20. Incident settings.** Leave **Create incidents from alerts triggered by this analytics rule** enabled. Alert grouping can stay off or be switched on to group alerts into one incident when entities match; the screenshots below show both views of that page.

<p align="center"><a href="images/45-rule-wizard-incident-settings.png"><img src="images/45-rule-wizard-incident-settings.png" alt="Incident settings: create incidents enabled" width="900"></a><br><sub><em>Incident settings: create incidents enabled</em></sub></p>

<p align="center"><a href="images/46-rule-wizard-incident-grouping-config.png"><img src="images/46-rule-wizard-incident-grouping-config.png" alt="Incident settings: alert grouping configuration" width="640"></a><br><sub><em>Incident settings: alert grouping configuration</em></sub></p>

<p align="center"><a href="images/47-rule-wizard-incident-grouping-reopen.png"><img src="images/47-rule-wizard-incident-grouping-reopen.png" alt="Incident settings: grouping by matching entities" width="640"></a><br><sub><em>Incident settings: grouping by matching entities</em></sub></p>

**21. Review + create.** Save the rule. It runs on its schedule, or you can temporarily lower the threshold to force a test incident.

---

## Part E — Triage the incident

**22. Open the incident queue.** The rule fired repeatedly, so the queue shows many `Brute Force Alert` incidents. Grouping alerts by entity (step 20) would fold these into fewer incidents.

<p align="center"><a href="images/48-incidents-list-brute-force.png"><img src="images/48-incidents-list-brute-force.png" alt="Incidents page with several Brute Force Alert incidents" width="640"></a><br><sub><em>Incidents page with several Brute Force Alert incidents</em></sub></p>

<p align="center"><a href="images/49-incidents-queue-overview.png"><img src="images/49-incidents-queue-overview.png" alt="Incident queue overview in the Defender portal" width="900"></a><br><sub><em>Incident queue overview in the Defender portal</em></sub></p>

<details>
<summary>Two more views of the incident list</summary>

<p align="center"><a href="images/03-incidents-list-after-resolve.png"><img src="images/03-incidents-list-after-resolve.png" alt="Incidents list after resolving, several Brute Force Alert rows" width="640"></a><br><sub><em>Incidents list after resolving, several Brute Force Alert rows</em></sub></p>

<p align="center"><a href="images/04-incidents-list-detection-source.png"><img src="images/04-incidents-list-detection-source.png" alt="Incidents list scrolled right: Scheduled detection, Microsoft Sentinel as product" width="640"></a><br><sub><em>Incidents list scrolled right: Scheduled detection, Microsoft Sentinel as product</em></sub></p>

</details>

**23. Open an incident and read it.** I worked on **incident 29**: severity Medium, 17 alerts, all mapped to the *Credential access* tactic, first activity 26 Sep 2026 and last activity 27 Sep 2026.

<p align="center"><a href="images/50-incident-29-overview.png"><img src="images/50-incident-29-overview.png" alt="Incident 29 Brute Force Alert, Active and Unassigned" width="640"></a><br><sub><em>Incident 29 Brute Force Alert, Active and Unassigned</em></sub></p>

<p align="center"><a href="images/51-incident-29-summary.png"><img src="images/51-incident-29-summary.png" alt="Incident 29 Summary: 17 of 17 alerts in Credential access" width="900"></a><br><sub><em>Incident 29 Summary: 17 of 17 alerts in Credential access</em></sub></p>

---

## Part F — Remediate

**24. Pick the attacker to block.** Use the top-attacker query to choose the IP with the highest failed-logon count. Here the top six rows are all `80.94.95.83` (between 5,379 and 5,388 failures each across the accounts `ADMINISTRATOR`, `ADMIN`, `USER`, `BACKUP`, `ADMINISTRADOR` and `SYSTEM`).

<p align="center"><a href="images/52-logs-failed-logons-ip-account-results.png"><img src="images/52-logs-failed-logons-ip-account-results.png" alt="Top-attacker query: 80.94.95.83 leads with thousands of failures per account name" width="900"></a><br><sub><em>Top-attacker query: 80.94.95.83 leads with thousands of failures per account name</em></sub></p>

**25. Add an NSG Deny rule.** Go to the VM → **Networking → Network settings → Create port rule → Inbound port rule** and create a rule with:

- Source: **IP Addresses** → the attacker IP
- Destination port: `3389`
- Action: **Deny**
- **Priority lower than the Allow-RDP rule**
- Name: `Deny-BruteForce-80.94.95.83`

<p align="center"><a href="images/53-nsg-create-port-rule-menu.png"><img src="images/53-nsg-create-port-rule-menu.png" alt="Create port rule → Inbound port rule" width="640"></a><br><sub><em>Create port rule → Inbound port rule</em></sub></p>

<p align="center"><a href="images/54-nsg-block-rule-source-ip.png"><img src="images/54-nsg-block-rule-source-ip.png" alt="The new rule: source IP and destination port 3389" width="640"></a><br><sub><em>The new rule: source IP and destination port 3389</em></sub></p>

> **Why priority matters.** An NSG evaluates rules from the **lowest number to the highest** and stops at the first match. The form pre-fills the next free priority (**310** in the screenshot below). My Allow-RDP rule is at **300**, so a Deny at 310 would never be reached and the attacker would stay connected. I changed it to **100**.

<p align="center"><a href="images/55-nsg-block-rule-priority-310-mistake.png"><img src="images/55-nsg-block-rule-priority-310-mistake.png" alt="The form pre-filled with priority 310, which would sit below Allow-RDP (300)" width="640"></a><br><sub><em>The form pre-filled with priority 310, which would sit below Allow-RDP (300)</em></sub></p>

<p align="center"><a href="images/56-nsg-block-rule-priority-100.png"><img src="images/56-nsg-block-rule-priority-100.png" alt="The Deny rule with priority 100" width="640"></a><br><sub><em>The Deny rule with priority 100</em></sub></p>

<p align="center"><a href="images/57-nsg-rules-after-block.png"><img src="images/57-nsg-rules-after-block.png" alt="Final rule list: Deny at priority 100 sits above Allow-RDP at 300" width="900"></a><br><sub><em>Final rule list: Deny at priority 100 sits above Allow-RDP at 300</em></sub></p>

**26. Verify the block.** Re-run the failed-logon query filtered to that IP and confirm no new attempts arrive after the rule took effect (allow a few minutes).

**27. Close the incident with a comment.** Open the incident → **Manage incident**, assign it to yourself, set the status to **Resolved**, choose a classification, and write the remediation note.

<p align="center"><a href="images/58-incident-manage-before-resolve.png"><img src="images/58-incident-manage-before-resolve.png" alt="Manage incident before resolving: Unassigned, Active, unclassified" width="900"></a><br><sub><em>Manage incident before resolving: Unassigned, Active, unclassified</em></sub></p>

<p align="center"><a href="images/59-incident-classification-options.png"><img src="images/59-incident-classification-options.png" alt="Classification options: True positive, Informational, False positive" width="640"></a><br><sub><em>Classification options: True positive, Informational, False positive</em></sub></p>

My resolution comment reads: *"Blocked source IP 80.94.95.83 via NSG deny rule (priority 100); verified no further attempts. Consolidated duplicate incidents (28, 30, 1–8, etc.) into this one as they represent the same attack."* Classification: **True positive — Malicious user activity**.

<p align="center"><a href="images/60-incident-manage-resolve.png"><img src="images/60-incident-manage-resolve.png" alt="Resolving the incident: assignee, status Resolved, comment and classification" width="640"></a><br><sub><em>Resolving the incident: assignee, status Resolved, comment and classification</em></sub></p>

<p align="center"><a href="images/61-incident-manage-resolve-assignee.png"><img src="images/61-incident-manage-resolve-assignee.png" alt="The Manage incident panel with the assignee and Resolved status" width="640"></a><br><sub><em>The Manage incident panel with the assignee and Resolved status</em></sub></p>

<p align="center"><a href="images/62-incident-29-resolved.png"><img src="images/62-incident-29-resolved.png" alt="Incident 29 now Resolved" width="640"></a><br><sub><em>Incident 29 now Resolved</em></sub></p>

**28. Clean up.** When you have the data and screenshots, **stop (deallocate)** the VM if you may reuse it, or **delete** it, to stop paying for compute.

---

## Results

| Item | Result |
|---|---|
| Data pipeline | Windows Security events from the VM flowing into `law-soc-lab` through a DCR |
| Top attacker | `80.94.95.83`, about 31.5K failed logons in the workbook chart |
| Detection | `Brute Force Alert` scheduled rule (MITRE T1110) producing incidents |
| Incident | 29, 17 alerts, resolved as **True positive — Malicious user activity** |
| Remediation | NSG deny rule `Deny-BruteForce-80.94.95.83` at priority 100 |

## Skills shown

KQL · Microsoft Sentinel analytics rules · MITRE ATT&CK mapping · incident triage and documentation · NSG hardening · Azure resource organisation

---

⬅️ [Back to the main README](../README.md) · ➡️ [Project 2 — Log analysis & KQL](../02-log-analysis-kql/README.md)
