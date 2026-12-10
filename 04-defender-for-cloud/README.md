# Project 4 — Defender for Cloud: posture review and remediation

> **Platform:** Microsoft Defender for Cloud (Foundational CSPM, free tier) on the Azure free-trial subscription

Defender for Cloud scores how well your Azure resources follow security best practice (the **Secure Score**) and lists **recommendations** to improve it. This project reads that score, picks recommendations that apply to the honeypot subscription, works through the ones that can be addressed at no cost, then checks the score again.

## What this project demonstrates

- Reading a **Secure Score** and the recommendations behind it (cloud security posture management, CSPM)
- Triage: what the risk level means and which items are worth fixing in a lab
- Remediation in two places: the Defender for Cloud **Email notifications** setting and the VM's **Disk settings** with an **Azure Key Vault**
- Noticing a platform change (the Azure Disk Encryption retirement notice) instead of blindly following an older guide

## Workflow

```mermaid
flowchart LR
    A["Open Defender for Cloud<br/>Secure Score 80% (start)"] --> B["Review recommendations<br/>26, all Low risk"]
    B --> C["Security contact email<br/>(Environment settings)"]
    C --> D["Disk encryption settings<br/>(Key Vault + key)"]
    D --> E["Re-check Secure Score<br/>83% (later)"]
```

## Before you start

- The Azure free-trial subscription from [Project 1](../01-sentinel-honeypot/README.md) (`vm-honeypot` in `rg-soc-lab`).
- **Cost:** Foundational CSPM is free and is normally switched on by default. If you see no score, open **Environment settings → your subscription** and make sure the **Foundational CSPM** plan is **On**. Key Vault (Standard) is billed per operation and costs very little at lab scale. Do **not** switch on the paid Defender plans (Storage, Resource Manager and so on) just to raise the score.

---

## Part A — Read the "before" score

**1. Open Defender for Cloud.** In the Azure portal search bar type `Microsoft Defender for Cloud` and open it.

<p align="center"><a href="images/03-search-defender-for-cloud.png"><img src="images/03-search-defender-for-cloud.png" alt="Portal search for &quot;microsoft defender for cloud&quot;" width="640"></a><br><sub><em>Portal search for &quot;microsoft defender for cloud&quot;</em></sub></p>

**2. Note the Secure Score.** On **Overview** the *Security posture* card shows the **Total secure score**. Mine was **80%**, with 26 recommendations in total, all of them **Low** risk (0 critical, 0 high, 0 medium) and 0 attack paths. This is the "before" number.

<p align="center"><a href="images/04-defender-for-cloud-overview.png"><img src="images/04-defender-for-cloud-overview.png" alt="Defender for Cloud Overview: Security posture, secure score 80%, 26 recommendations all Low" width="640"></a><br><sub><em>Defender for Cloud Overview: Security posture, secure score 80%, 26 recommendations all Low</em></sub></p>


---

## Part B — Review the recommendations

**3. Open Recommendations** and sort by **Risk level**. My list included:

| Recommendation | Affected resource |
|---|---|
| Windows virtual machines should enable Azure Disk Encryption | `vm-honeypot` |
| Virtual machines and virtual machine scale sets should… (encryption at host) | `vm-honeypot` |
| There should be more than one owner assigned to subscriptions | the subscription |
| Subscriptions should have a contact email address for security issues | the subscription |
| Privileged roles should not have permanent access… | my user account |
| Microsoft Defender for Storage plan should be enabled… | the subscription |
| Microsoft Defender for Resource Manager should be enabled | the subscription |

<p align="center"><a href="images/05-recommendations-list.png"><img src="images/05-recommendations-list.png" alt="Recommendations list: disk encryption, contact email, owners, Defender plans (subscription ID partly blurred)" width="640"></a><br><sub><em>Recommendations list: disk encryption, contact email, owners, Defender plans (subscription ID partly blurred)</em></sub></p>

**How I chose what to fix.** Everything here is Low risk. I picked the two I could fix at no cost and without weakening the lab: the **security contact email** and **disk encryption** on `vm-honeypot`. The Defender plans cost money, a second subscription owner is not meaningful for a one-person lab, and permanent privileged access needs Privileged Identity Management (an Entra ID P2 feature, see [Project 5](../05-entra-id-iam/README.md)).

---

## Part C — Security contact email

**4. Open the recommendation.** Click *Subscriptions should have a contact email address for security issues*. Its **Take action** tab only offers *Workflow automation*, so the actual fix is a setting elsewhere.

<p align="center"><a href="images/06-recommendation-contact-email.png"><img src="images/06-recommendation-contact-email.png" alt="Recommendation &quot;Subscriptions should have a contact email address for security issues&quot;, Take action tab" width="640"></a><br><sub><em>Recommendation &quot;Subscriptions should have a contact email address for security issues&quot;, Take action tab</em></sub></p>

**5. Set the notification contact.** Go to **Environment settings → your subscription → Settings → Email notifications**:

- **All users with the following roles:** `Owner, AccountAdmin, Contributor, ServiceAdmin`
- **Additional email addresses:** your own address
- **Notify about alerts with the following severity (or higher):** `High`
- **Notify about attack paths with the following risk level (or higher):** `Critical`

Then click **Save**.

<p align="center"><a href="images/07-email-notifications-settings.png"><img src="images/07-email-notifications-settings.png" alt="Email notifications settings: roles, additional email address, High severity, attack paths Critical (email blurred)" width="900"></a><br><sub><em>Email notifications settings: roles, additional email address, High severity, attack paths Critical (email blurred)</em></sub></p>

---

## Part D — Disk encryption on `vm-honeypot`: Key Vault and key

**6. Open the recommendation.** *Windows virtual machines should enable Azure Disk Encryption* points you to two onboarding paths: **Encryption at host** and **Azure Disk Encryption (ADE)**.

<p align="center"><a href="images/08-recommendation-disk-encryption.png"><img src="images/08-recommendation-disk-encryption.png" alt="Recommendation &quot;Windows virtual machines should enable Azure Disk Encryption&quot; with remediation steps" width="640"></a><br><sub><em>Recommendation &quot;Windows virtual machines should enable Azure Disk Encryption&quot; with remediation steps</em></sub></p>

**7. Look at the VM's disks.** Open `vm-honeypot → Disks`. It has one **Premium SSD LRS** OS disk and no data disks.

<p align="center"><a href="images/09-vm-disks-blade.png"><img src="images/09-vm-disks-blade.png" alt="vm-honeypot &gt; Disks: OS disk Premium SSD LRS, no data disks" width="640"></a><br><sub><em>vm-honeypot &gt; Disks: OS disk Premium SSD LRS, no data disks</em></sub></p>

**8. Open Disk settings.** The page offers *Ultra disk compatibility*, *Encryption at host* and *Encryption settings*. *Disks to encrypt* starts as **None**.

<p align="center"><a href="images/10-disk-settings-encryption-at-host.png"><img src="images/10-disk-settings-encryption-at-host.png" alt="Disk settings: Encryption at host and encryption settings, Disks to encrypt = None" width="640"></a><br><sub><em>Disk settings: Encryption at host and encryption settings, Disks to encrypt = None</em></sub></p>

> **Platform change to know about.** The portal shows a banner: *"Azure Disk Encryption for virtual machines and virtual machine scale sets will be retired on 15 September 2028. To avoid service disruption, migrate to encryption at host before this date."* So for anything long-lived, **Encryption at host** is the path Microsoft is steering you to. I kept going with ADE anyway to practise the Key Vault workflow.

<p align="center"><a href="images/11-disk-settings-ade-retirement-banner.png"><img src="images/11-disk-settings-ade-retirement-banner.png" alt="Disk settings with the banner that Azure Disk Encryption retires on 15 September 2028" width="640"></a><br><sub><em>Disk settings with the banner that Azure Disk Encryption retires on 15 September 2028</em></sub></p>

**9. Choose what to encrypt.** Set **Disks to encrypt** to `OS and data disks`. ADE needs a **Key Vault** (and optionally a key), and the three dropdowns are empty until you create one. Note the blue message on this page: *"Virtual machine must be stopped/deallocated to update host based encryption."*

<p align="center"><a href="images/12-disk-encryption-select-key-vault.png"><img src="images/12-disk-encryption-select-key-vault.png" alt="Disk settings: Disks to encrypt = OS and data disks, key vault, key and version dropdowns empty" width="640"></a><br><sub><em>Disk settings: Disks to encrypt = OS and data disks, key vault, key and version dropdowns empty</em></sub></p>

**10. Create a Key Vault.** Click **Create new** under *Key vault*.

- **Basics:** resource group `rg-soc-lab`, name `MyKeyVault8`, region *South Africa North*, pricing tier *Standard*
- **Access configuration:** permission model **Azure role-based access control (recommended)**, and under *Resource access* tick **Azure Virtual Machines for deployment**, **Azure Resource Manager for template deployment** and **Azure Disk Encryption for volume encryption**
- Review + create

<p align="center"><a href="images/13-create-key-vault-basics.png"><img src="images/13-create-key-vault-basics.png" alt="Create a key vault, Basics: rg-soc-lab, MyKeyVault8, South Africa North, Standard" width="640"></a><br><sub><em>Create a key vault, Basics: rg-soc-lab, MyKeyVault8, South Africa North, Standard</em></sub></p>

<p align="center"><a href="images/14-create-key-vault-access-config.png"><img src="images/14-create-key-vault-access-config.png" alt="Create a key vault, Access configuration: Azure RBAC with the three resource-access boxes ticked" width="640"></a><br><sub><em>Create a key vault, Access configuration: Azure RBAC with the three resource-access boxes ticked</em></sub></p>

**11. Create a key.** Back in Disk settings click **Create new** under *Key*. I first created `key-honeypot` (RSA 2048) and selected it, then created a second key, `key-honeypot-rsa` (RSA 4096), and selected that one instead.

<details>
<summary>First attempt: key-honeypot (RSA 2048) created and selected in Disk settings</summary>

<p align="center"><a href="images/01-create-key-first-attempt.png"><img src="images/01-create-key-first-attempt.png" alt="Create a key: name key-honeypot, RSA 2048" width="640"></a><br><sub><em>Create a key: name key-honeypot, RSA 2048</em></sub></p>

<p align="center"><a href="images/02-disk-encryption-key-selected.png"><img src="images/02-disk-encryption-key-selected.png" alt="Disk settings with MyKeyVault8 and key-honeypot selected" width="640"></a><br><sub><em>Disk settings with MyKeyVault8 and key-honeypot selected</em></sub></p>

</details>

<p align="center"><a href="images/15-create-key-rsa-4096.png"><img src="images/15-create-key-rsa-4096.png" alt="Create a key: key-honeypot-rsa, RSA 4096; &quot;Deployment in progress&quot; notification in rg-soc-lab" width="640"></a><br><sub><em>Create a key: key-honeypot-rsa, RSA 4096; &quot;Deployment in progress&quot; notification in rg-soc-lab</em></sub></p>

**12. Select the vault, key and version.** The dropdowns now show `MyKeyVault8`, `key-honeypot-rsa` and the current key version. The portal notes that the VM must be stopped/deallocated to update the host-based setting, so plan for downtime when you apply it.

<p align="center"><a href="images/16-disk-encryption-key-rsa-selected.png"><img src="images/16-disk-encryption-key-rsa-selected.png" alt="Disk settings with MyKeyVault8 and key-honeypot-rsa selected" width="640"></a><br><sub><em>Disk settings with MyKeyVault8 and key-honeypot-rsa selected</em></sub></p>

---

## Part E — Re-check the score

**13. Wait, then look again.** Secure Score is recalculated periodically, not instantly, so come back after a few hours. Mine showed **83%** (it was 80% at the start), with 28 recommendations, all Low.

<p align="center"><a href="images/17-secure-score-83.png"><img src="images/17-secure-score-83.png" alt="Defender for Cloud Security posture: secure score 83%" width="900"></a><br><sub><em>Defender for Cloud Security posture: secure score 83%</em></sub></p>

**14. Export the evidence.** **Recommendations → Download CSV report** exports every recommendation. I exported mine but I am **not publishing the file**, because every row carries the full subscription and resource IDs. Keep it locally, or blur the ID columns before sharing it.

---

## Remediation

| Recommendation | What the fix is | Decision |
|---|---|---|
| Subscriptions should have a contact email address | Email notifications → add an address, High severity | Email notification settings entered (Part C) |
| Windows VM disk encryption (ADE) / encryption at host | Key Vault `MyKeyVault8` + key, Disk settings | Key Vault and key created and selected in Disk settings (Part D) |
| More than one subscription owner | Add a second Owner | Accepted: not meaningful for a one-person lab |
| Privileged roles should not have permanent access | Privileged Identity Management (just-in-time roles) | Accepted: needs Entra ID P2 |
| Defender for Storage / Resource Manager plans | Enable the paid plans | Accepted: paid plans, no value in a lab |

> **Accepted exception.** `vm-honeypot` exposes RDP to the internet **on purpose** (that is the whole point of [Project 1](../01-sentinel-honeypot/README.md)). A management-ports recommendation for it would be recorded as an *accepted risk*, not fixed.

## Skills shown

Cloud security posture management (CSPM) · Secure Score and recommendation triage · risk-based prioritisation · Azure Key Vault, keys and disk-encryption settings · security contact and notification configuration · noticing and recording platform changes

---

⬅️ [Project 3](../03-soar-playbook/README.md) · [Main README](../README.md) · ➡️ [Project 5 — Entra ID & IAM](../05-entra-id-iam/README.md)
