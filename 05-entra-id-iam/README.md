# Project 5 — Entra ID & IAM: users, groups, Conditional Access, SSPR and a least-privilege role

> **Platform:** Microsoft Entra ID + Azure RBAC (same free-trial tenant as the other Azure projects)

Identity is where most real attacks start. Projects 1 and 2 showed thousands of password guesses against `ADMINISTRATOR`, `ADMIN` and `USER`. This project builds the identity-side controls that answer that: test accounts, a group to manage them, MFA and legacy-authentication policies, self-service password reset, and a custom role that grants read access only.

## What this project demonstrates

- Creating and organising identities: **users** and a **security group**
- **Conditional Access** policies: require MFA for a group, block legacy authentication for everyone
- **Self-service password reset (SSPR)** scoped to a group
- **Least privilege** with a **custom Azure RBAC role** (read-only actions)
- Where to look for evidence: Entra **Sign-in logs**

## What gets built

```mermaid
flowchart TD
    U["Test users<br/>Analyst1, Analyst2, Analyst3"] --> G["Security group<br/>SOC-Analysts"]
    G --> CA1["Conditional Access<br/>MFA-Analysts<br/>(Report-only)"]
    G --> SSPR["Self-service password reset<br/>scoped to SOC-Analysts"]
    ALL["All users"] --> CA2["Conditional Access<br/>Block-Legacy-Auth"]
    ROLE["Custom role<br/>SOC-Reader-Limited"] --> RG["Scope: rg-soc-lab"]
```

> **Use throwaway accounts only.** Never put a real person's identity, or an account you care about, into a lab policy. The initial passwords in the screenshots are blurred; do not publish yours.

---

## Part A — Users and a group

**1. Open Microsoft Entra ID.** In the Azure portal search bar type `entra id` and open **Microsoft Entra ID**.

<p align="center"><a href="images/01-search-entra-id.png"><img src="images/01-search-entra-id.png" alt="Portal search for &quot;entra id&quot; (email blurred)" width="640"></a><br><sub><em>Portal search for &quot;entra id&quot; (email blurred)</em></sub></p>

**2. Create the first test user.** Go to **Users → New user → Create new user**.

<p align="center"><a href="images/02-users-new-user-menu.png"><img src="images/02-users-new-user-menu.png" alt="Entra Users: New user &gt; Create new user" width="640"></a><br><sub><em>Entra Users: New user &gt; Create new user</em></sub></p>

On the **Basics** tab:

- **User principal name:** `Analyst1` at your tenant's default `…onmicrosoft.com` domain
- **Display name:** `Analyst1`
- **Password:** set an initial password (or tick *Auto-generate password*)
- **Account enabled:** ticked

Click **Review + create → Create**, then repeat for `Analyst2` and `Analyst3`.

<p align="center"><a href="images/03-create-user-analyst1.png"><img src="images/03-create-user-analyst1.png" alt="Create new user: Analyst1 with an initial password and the account enabled (password and domain blurred)" width="640"></a><br><sub><em>Create new user: Analyst1 with an initial password and the account enabled (password and domain blurred)</em></sub></p>

**3. Create the group.** Go to **Groups → New group**.

<p align="center"><a href="images/04-groups-overview.png"><img src="images/04-groups-overview.png" alt="Entra Groups overview with New group" width="640"></a><br><sub><em>Entra Groups overview with New group</em></sub></p>

- **Group type:** Security
- **Group name:** `SOC-Analysts`
- **Membership type:** Assigned
- **Owners:** one owner (yourself)

**4. Add the members.** Click **Members → Add members** and select `Analyst1`, `Analyst2` and `Analyst3`.

<p align="center"><a href="images/05-group-add-members.png"><img src="images/05-group-add-members.png" alt="Add members to the group: Analyst1, Analyst2, Analyst3 selected (UPNs blurred)" width="640"></a><br><sub><em>Add members to the group: Analyst1, Analyst2, Analyst3 selected (UPNs blurred)</em></sub></p>

Back on the form it should read *3 members selected*. Click **Create**.

<p align="center"><a href="images/06-new-group-soc-analysts.png"><img src="images/06-new-group-soc-analysts.png" alt="New Group: Security, SOC-Analysts, Assigned, 1 owner, 3 members selected" width="640"></a><br><sub><em>New Group: Security, SOC-Analysts, Assigned, 1 owner, 3 members selected</em></sub></p>

**5. Check it.** The group now appears in **All groups**.

<p align="center"><a href="images/07-groups-all-soc-analysts.png"><img src="images/07-groups-all-soc-analysts.png" alt="All groups list showing SOC-Analysts" width="640"></a><br><sub><em>All groups list showing SOC-Analysts</em></sub></p>

---

## Part B — Conditional Access

Conditional Access (CA) policies are "if this user, on this app, in this situation, then require or block something". Go to **Microsoft Entra ID → Security → Conditional Access → Policies**. My policy list was empty, so these were the first two policies.

<p align="center"><a href="images/08-conditional-access-policies.png"><img src="images/08-conditional-access-policies.png" alt="Conditional Access Policies page, New policy" width="640"></a><br><sub><em>Conditional Access Policies page, New policy</em></sub></p>

### Policy 1 — `MFA-Analysts`: require MFA for the analysts

**6. Name and users.** Click **New policy**, name it `MFA-Analysts`. Under **Users** choose *Select users and groups* and add `Analyst1`, `Analyst2`, `Analyst3` and the group `SOC-Analysts` (the form reads *3 users, 1 group*). **Target resources:** all resources (formerly "all cloud apps").

<p align="center"><a href="images/09-ca-policy-mfa-analysts-name.png"><img src="images/09-ca-policy-mfa-analysts-name.png" alt="New policy: name MFA-Analysts, Users and groups selected, Enable policy = Report-only (email blurred)" width="900"></a><br><sub><em>New policy: name MFA-Analysts, Users and groups selected, Enable policy = Report-only (email blurred)</em></sub></p>

<p align="center"><a href="images/10-ca-policy-mfa-analysts-users.png"><img src="images/10-ca-policy-mfa-analysts-users.png" alt="New policy: Analyst1 to Analyst3 and the group SOC-Analysts included (UPNs blurred)" width="900"></a><br><sub><em>New policy: Analyst1 to Analyst3 and the group SOC-Analysts included (UPNs blurred)</em></sub></p>

**7. Grant control.** Under **Grant** choose **Grant access → Require multifactor authentication**.

<p align="center"><a href="images/11-ca-policy-mfa-analysts-grant.png"><img src="images/11-ca-policy-mfa-analysts-grant.png" alt="Grant pane: Grant access, Require multifactor authentication ticked" width="900"></a><br><sub><em>Grant pane: Grant access, Require multifactor authentication ticked</em></sub></p>

**8. Start in Report-only.** Leave **Enable policy** on **Report-only** so the policy is evaluated and logged but not enforced. Switch to **On** only after you have checked the sign-in logs.

> **What the banner says.** At the bottom of the form the portal warns: *"You must first disable security defaults before enabling a Conditional Access policy."* Security defaults and Conditional Access are alternatives, so a new tenant that still has security defaults on cannot enforce a policy set to **On** until you turn them off. Do that only when your own CA policies replace what security defaults were doing (MFA for admins and legacy-protocol blocking), never to "get a policy to save".

### Policy 2 — `Block-Legacy-Auth`: block old protocols

**9. Name, users and resources.** New policy `Block-Legacy-Auth`. **Users:** All users. **Target resources:** all resources.

<p align="center"><a href="images/12-ca-policy-block-legacy-auth-name.png"><img src="images/12-ca-policy-block-legacy-auth-name.png" alt="Block-Legacy-Auth: all users, all resources, Enable policy toggle" width="900"></a><br><sub><em>Block-Legacy-Auth: all users, all resources, Enable policy toggle</em></sub></p>

**10. Condition: client apps.** **Conditions → Client apps → Configure: Yes**, and tick the legacy clients: **Exchange ActiveSync clients** and **Other clients**.

<p align="center"><a href="images/13-ca-policy-block-legacy-auth-client-apps.png"><img src="images/13-ca-policy-block-legacy-auth-client-apps.png" alt="Client apps pane: legacy authentication clients (Exchange ActiveSync, Other clients) ticked" width="900"></a><br><sub><em>Client apps pane: legacy authentication clients (Exchange ActiveSync, Other clients) ticked</em></sub></p>

**11. Grant control: block.** **Grant → Block access**.

<p align="center"><a href="images/14-ca-policy-block-legacy-auth-grant.png"><img src="images/14-ca-policy-block-legacy-auth-grant.png" alt="Grant pane: Block access selected" width="900"></a><br><sub><em>Grant pane: Block access selected</em></sub></p>

---

## Part C — Self-service password reset

**12. Open Password reset.** Search `password reset` and open it.

<p align="center"><a href="images/15-search-password-reset.png"><img src="images/15-search-password-reset.png" alt="Portal search for &quot;password reset&quot;" width="640"></a><br><sub><em>Portal search for &quot;password reset&quot;</em></sub></p>

**13. Scope it to the analysts.** Under **Properties** set **Self service password reset enabled** to **Selected** and choose the group `SOC-Analysts`. (The Save button is greyed out in the screenshot, so there were no pending changes when I captured it.) The authentication-methods requirement lives on the **Authentication methods** page; the portal also states that admins are always enabled for SSPR and must use two methods.

<p align="center"><a href="images/16-sspr-properties-soc-analysts.png"><img src="images/16-sspr-properties-soc-analysts.png" alt="Password reset &gt; Properties: SSPR set to Selected, group SOC-Analysts" width="640"></a><br><sub><em>Password reset &gt; Properties: SSPR set to Selected, group SOC-Analysts</em></sub></p>

---

## Part D — Custom RBAC role (least privilege)

A custom role lets you hand out *only* the read permissions a task needs instead of Reader, Contributor or Owner.

**14. Start the role.** Open the resource group `rg-soc-lab → Access control (IAM) → Add → Add custom role`.

<p align="center"><a href="images/17-iam-add-custom-role-menu.png"><img src="images/17-iam-add-custom-role-menu.png" alt="rg-soc-lab Access control (IAM): Add &gt; Add custom role" width="640"></a><br><sub><em>rg-soc-lab Access control (IAM): Add &gt; Add custom role</em></sub></p>

**15. Basics.** Name it `SOC-Reader-Limited` and choose **Start from scratch**.

<p align="center"><a href="images/18-custom-role-basics.png"><img src="images/18-custom-role-basics.png" alt="Create a custom role, Basics: name SOC-Reader-Limited, start from scratch" width="640"></a><br><sub><em>Create a custom role, Basics: name SOC-Reader-Limited, start from scratch</em></sub></p>

**16. Permissions.** Add only read actions:

- `Microsoft.Compute/virtualMachines/read`
- `Microsoft.OperationalInsights/workspaces/read`

<p align="center"><a href="images/19-custom-role-perm-compute-read.png"><img src="images/19-custom-role-perm-compute-read.png" alt="Permissions: Microsoft.Compute/virtualMachines/read ticked" width="640"></a><br><sub><em>Permissions: Microsoft.Compute/virtualMachines/read ticked</em></sub></p>

<p align="center"><a href="images/20-custom-role-perm-workspace-read.png"><img src="images/20-custom-role-perm-workspace-read.png" alt="Permissions: Microsoft.OperationalInsights/workspaces/read ticked" width="640"></a><br><sub><em>Permissions: Microsoft.OperationalInsights/workspaces/read ticked</em></sub></p>

**17. Assign it.** Back in **Access control (IAM)** choose **Add → Add role assignment**, search `SOC-` and pick the custom role (it shows as type *CustomRole*), then choose the member.

<p align="center"><a href="images/21-iam-add-role-assignment-menu.png"><img src="images/21-iam-add-role-assignment-menu.png" alt="rg-soc-lab Access control (IAM): Add &gt; Add role assignment" width="640"></a><br><sub><em>rg-soc-lab Access control (IAM): Add &gt; Add role assignment</em></sub></p>

<p align="center"><a href="images/22-role-assignment-pick-custom-role.png"><img src="images/22-role-assignment-pick-custom-role.png" alt="Add role assignment: SOC-Reader-Limited found under Job function roles" width="640"></a><br><sub><em>Add role assignment: SOC-Reader-Limited found under Job function roles</em></sub></p>

On the **Assignment type** tab the role shows as **Active / Permanent**. The *Eligible* option is for Privileged Identity Management, which the portal says needs a valid license.

<p align="center"><a href="images/23-role-assignment-type.png"><img src="images/23-role-assignment-type.png" alt="Add role assignment, Assignment type: selected role SOC-Reader-Limited" width="640"></a><br><sub><em>Add role assignment, Assignment type: selected role SOC-Reader-Limited</em></sub></p>

---

## Part E — Look for evidence in the sign-in logs

**18. Open Sign-in logs.** **Microsoft Entra ID → Monitoring → Sign-in logs**, pick a sign-in and read its **Activity Details**. For Conditional Access work the tabs that matter are **Conditional access** (policies that were enforced) and **Report only** (policies that were only evaluated). My capture shows the **Basic info** tab of one of my own sign-ins: authentication requirement *Multifactor authentication*, status *Success*.

<p align="center"><a href="images/24-entra-signin-logs-detail.png"><img src="images/24-entra-signin-logs-detail.png" alt="Entra Sign-in logs: Activity Details of a sign-in event (email, IDs and UPN blurred)" width="900"></a><br><sub><em>Entra Sign-in logs: Activity Details of a sign-in event (email, IDs and UPN blurred)</em></sub></p>

---

## Remediation

This project is mostly **preventive** remediation, mapping each weakness seen in the earlier projects to a control:

| Weakness | Control configured here |
|---|---|
| Password guessing against generic accounts (Projects 1 and 2) | Conditional Access policy `MFA-Analysts` (Report-only first) |
| Old protocols that cannot do MFA (Exchange ActiveSync, "other clients") | Conditional Access policy `Block-Legacy-Auth` |
| Locked-out or forgotten passwords handled by hand | SSPR scoped to `SOC-Analysts` |
| Over-privileged access | `SOC-Reader-Limited`: read-only VM and workspace actions |

**Recommended response if an account is compromised:**

1. Reset the password and revoke active sessions.
2. Review **Sign-in logs** and **Audit logs** for the account (new locations, new MFA methods, role changes).
3. Disable the account while investigating.
4. Re-enable it only after the credentials and MFA methods are confirmed clean.

## Skills shown

Entra ID user and group administration · Conditional Access design (MFA, legacy-auth blocking, Report-only rollout) · SSPR · Azure RBAC and custom roles · least privilege · reading Entra sign-in logs

---

⬅️ [Project 4](../04-defender-for-cloud/README.md) · [Main README](../README.md) · ➡️ [Project 6 — Threat intelligence](../06-threat-intelligence/README.md)
