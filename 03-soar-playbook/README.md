# Project 3 — SOAR Playbook: automatic incident notification and tagging with Logic Apps

> **Platform:** Azure Logic Apps (Consumption) + Microsoft Sentinel automation

A SOAR playbook responds to incidents without waiting for an analyst. This one fires when the Project 1 `Brute Force Alert` rule creates an incident, emails the details, then checks the severity: incidents that are not High are tagged `Auto-Escalated`, and High-severity incidents take a separate branch that retrieves the incident.

## What this project demonstrates

- Building a **Logic App playbook** with the Microsoft Sentinel *incident* trigger
- Using dynamic content (incident title, severity, description, URL) in a notification
- Branching logic with a **Condition** and the Sentinel **Update incident** action
- Attaching a playbook to detections with an **automation rule**
- Testing the playbook by checking that its notification email arrives

## Architecture

```mermaid
flowchart LR
    A["Analytics rule<br/>Brute Force Alert"] --> B["Incident created"]
    B --> C["Automation rule<br/>Run playbook"]
    C --> D["Logic App<br/>la-notify-team"]
    D --> E["Send an email (V2)"]
    E --> F{"Condition<br/>on severity"}
    F -- True --> G["Get incident<br/>(High severity)"]
    F -- False --> H["Update incident<br/>tag Auto-Escalated"]
```

---

## Part A — Create the playbook

**1. Start from the Automation page.** In the Defender portal open **Microsoft Sentinel → Configuration → Automation → Create → Logic App playbook** and choose **Playbook with incident trigger**.

<p align="center"><a href="images/01-automation-create-playbook-menu.png"><img src="images/01-automation-create-playbook-menu.png" alt="Automation → Create → Logic App playbook: playbook with incident trigger (Legacy), blank playbook and other options" width="640"></a><br><sub><em>Automation → Create → Logic App playbook: playbook with incident trigger (Legacy), blank playbook and other options</em></sub></p>

**2. Deploy the playbook template.**

- Playbook name: `la-notify-team`
- Resource group: `rg-soc-lab`, same region as your other resources
- Plan type: **Consumption**

<p align="center"><a href="images/02-playbook-template-basics.png"><img src="images/02-playbook-template-basics.png" alt="Deploy Playbook Template, Basics: name la-notify-team, subscription and resource group rg-soc-lab" width="900"></a><br><sub><em>Deploy Playbook Template, Basics: name la-notify-team, subscription and resource group rg-soc-lab</em></sub></p>

<p align="center"><a href="images/03-playbook-template-connections.png"><img src="images/03-playbook-template-connections.png" alt="Configure Connections: the Microsoft Sentinel API connection" width="900"></a><br><sub><em>Configure Connections: the Microsoft Sentinel API connection</em></sub></p>

<p align="center"><a href="images/04-playbook-template-review-create.png"><img src="images/04-playbook-template-review-create.png" alt="Review + Create: la-notify-team in rg-soc-lab, southafricanorth" width="900"></a><br><sub><em>Review + Create: la-notify-team in rg-soc-lab, southafricanorth</em></sub></p>

**3. Confirm the Logic App exists.** In the Azure portal, Logic apps shows `la-notify-team` as *Enabled* on the Consumption plan.

<p align="center"><a href="images/05-logic-apps-list.png"><img src="images/05-logic-apps-list.png" alt="Logic apps list: la-notify-team, Enabled, Consumption, rg-soc-lab" width="640"></a><br><sub><em>Logic apps list: la-notify-team, Enabled, Consumption, rg-soc-lab</em></sub></p>

**4. Open the designer.** The Microsoft Sentinel **incident trigger** is already in place. Click the **+** under it to add steps.

<p align="center"><a href="images/06-logic-app-designer-trigger.png"><img src="images/06-logic-app-designer-trigger.png" alt="Logic app designer with the Microsoft Sentinel incident trigger" width="900"></a><br><sub><em>Logic app designer with the Microsoft Sentinel incident trigger</em></sub></p>

---

## Part B — Add the actions

**5. Send an email.** Add **Send an email (V2)** (Office 365 Outlook), sign in to authorize the connector, then fill in:

- **To:** your own address
- **Subject:** `New Sentinel Incident`
- **Body:** insert the dynamic content *Incident Title*, *Incident Severity*, *Incident Description* and *Incident URL*

<p align="center"><a href="images/07-add-action-send-email.png"><img src="images/07-add-action-send-email.png" alt="Add an action: searching &quot;send email&quot; and choosing Send an email (V2)" width="640"></a><br><sub><em>Add an action: searching &quot;send email&quot; and choosing Send an email (V2)</em></sub></p>

<p align="center"><a href="images/08-send-email-v2-configured.png"><img src="images/08-send-email-v2-configured.png" alt="Send an email (V2) configured with Incident Title, Severity, Description and URL in the body" width="900"></a><br><sub><em>Send an email (V2) configured with Incident Title, Severity, Description and URL in the body</em></sub></p>

**6. Add a Condition.** Add the **Condition** control and compare the incident **Severity** to `High`.

<p align="center"><a href="images/09-add-action-condition.png"><img src="images/09-add-action-condition.png" alt="Add an action: searching &quot;condition&quot; and choosing Control → Condition" width="900"></a><br><sub><em>Add an action: searching &quot;condition&quot; and choosing Control → Condition</em></sub></p>

**7. False branch: tag the incident.** Add the Sentinel action **Update incident** and set **Tags to add** to `Auto-Escalated`.

<p align="center"><a href="images/10-add-action-update-incident.png"><img src="images/10-add-action-update-incident.png" alt="Add an action: searching &quot;update incident&quot;" width="900"></a><br><sub><em>Add an action: searching &quot;update incident&quot;</em></sub></p>

<p align="center"><a href="images/11-update-incident-tag-auto-escalated.png"><img src="images/11-update-incident-tag-auto-escalated.png" alt="Update incident with the tag Auto-Escalated under the False branch" width="900"></a><br><sub><em>Update incident with the tag Auto-Escalated under the False branch</em></sub></p>

**8. True branch: get the incident.** Add the Sentinel action **Get incident**, which retrieves the full incident record for High-severity incidents.

<p align="center"><a href="images/12-add-action-get-incident.png"><img src="images/12-add-action-get-incident.png" alt="Add an action: searching &quot;get incident&quot;" width="900"></a><br><sub><em>Add an action: searching &quot;get incident&quot;</em></sub></p>

<p align="center"><a href="images/13-get-incident-connected.png"><img src="images/13-get-incident-connected.png" alt="Get incident connected to Microsoft Sentinel" width="900"></a><br><sub><em>Get incident connected to Microsoft Sentinel</em></sub></p>

**9. Save.** The finished canvas: trigger → send email → condition → *True:* Get incident / *False:* Update incident.

<p align="center"><a href="images/14-designer-final-saved.png"><img src="images/14-designer-final-saved.png" alt="The finished workflow, saved successfully" width="900"></a><br><sub><em>The finished workflow, saved successfully</em></sub></p>

---

## Part C — Attach the playbook and test it

**10. Attach it with an automation rule.** In the Defender portal, playbooks are attached through **automation rules**. Open the analytics rule (or **Automation → Create → Automation rule**), go to **Automated response**, and add a rule whose action is **Run playbook → `la-notify-team`**. Leave expiration *Indefinite* and the order at 1.

<p align="center"><a href="images/15-rule-automated-response-empty.png"><img src="images/15-rule-automated-response-empty.png" alt="Analytics rule, Automated response step: no automation rules yet, Add new" width="640"></a><br><sub><em>Analytics rule, Automated response step: no automation rules yet, Add new</em></sub></p>

<p align="center"><a href="images/16-create-automation-rule-run-playbook.png"><img src="images/16-create-automation-rule-run-playbook.png" alt="Create new automation rule: action Run playbook, playbook la-notify-team, expiration Indefinite, order 1" width="640"></a><br><sub><em>Create new automation rule: action Run playbook, playbook la-notify-team, expiration Indefinite, order 1</em></sub></p>

**11. Check that it ran.** Trigger a test (wait for the rule to create an incident, or open an incident and run the playbook manually) and confirm the email arrives. The email shows the severity the incident carried when the playbook ran.

<p align="center"><a href="images/17-email-incident-link.png"><img src="images/17-email-incident-link.png" alt="The email sent by the playbook: &quot;Brute Force Alert&quot;, &quot;High&quot; and the incident link (IDs blurred)" width="640"></a><br><sub><em>The email sent by the playbook: &quot;Brute Force Alert&quot;, &quot;High&quot; and the incident link (IDs blurred)</em></sub></p>

<p align="center"><a href="images/18-email-inbox-new-sentinel-incident.png"><img src="images/18-email-inbox-new-sentinel-incident.png" alt="Inbox showing the playbook&#x27;s &quot;New Sentinel Incident&quot; emails" width="720"></a><br><sub><em>Inbox showing the playbook&#x27;s &quot;New Sentinel Incident&quot; emails</em></sub></p>

---

## Remediation

The playbook performs the **automated response**: it emails the team as soon as the incident is created, then tags incidents that are not High severity as `Auto-Escalated` so they are visible in the queue.

**Recommended response for a High-severity brute-force incident** (analyst steps after the email arrives):

1. Open the incident from the email link and note the targeted account and the source IP.
2. **Block the source IP** at the NSG (the method from [Project 1, Part F](../01-sentinel-honeypot/README.md#part-f--remediate)).
3. If any logon from that IP **succeeded** (event 4624), disable the account while you investigate and reset its credentials ([Project 5](../05-entra-id-iam/README.md) covers the test accounts and the compromised-account response).
4. Add a comment to the incident recording what you did, then resolve it.

## Skills shown

Logic Apps · Sentinel automation rules and playbooks · SOAR design (notify, branch, tag) · API connection authorisation

---

⬅️ [Project 2](../02-log-analysis-kql/README.md) · [Main README](../README.md) · ➡️ [Project 4 — Defender for Cloud](../04-defender-for-cloud/README.md)
