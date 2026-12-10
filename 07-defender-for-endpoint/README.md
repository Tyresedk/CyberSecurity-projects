# Project 7 — Microsoft Defender for Endpoint: onboard, detect, investigate, contain and remediate

> **Platform:** Microsoft Defender for Endpoint in the Microsoft Defender portal (https://security.microsoft.com)

Endpoint detection and response (EDR) watches what actually runs on a machine. This project puts an EDR agent on the honeypot VM, creates a safe detection, writes a custom detection rule for encoded PowerShell, and then works a response end to end: **isolate, scan, verify, release**.

## What this project demonstrates

- **Onboarding** a Windows machine to Defender for Endpoint with the local script
- Triggering and reading a safe test alert (**EICAR**) and its **process tree**
- **Advanced hunting** on `DeviceProcessEvents` and turning the query into a **custom detection rule** (MITRE T1059)
- **Response actions:** isolate the device, run an antivirus scan, track it in the **Action center**, release from isolation
- Recording the evidence for each step

## Workflow

```mermaid
flowchart LR
    A["Onboard vm-honepot<br/>local script"] --> B["EICAR test file<br/>alert + process tree"]
    B --> C["Hunt: encoded PowerShell<br/>DeviceProcessEvents"]
    C --> D["Custom detection rule<br/>Medium, T1059"]
    D --> E["Incident:<br/>Encoded PowerShell command executed"]
    E --> F["Isolate device"]
    F --> G["Full antivirus scan"]
    G --> H["Verify in Action center"]
    H --> I["Release from isolation"]
```

## Before you start

- The honeypot VM from [Project 1](../01-sentinel-honeypot/README.md). It shows as `vm-honepot` in these screenshots (see the naming note in Project 1).
- A **Defender for Endpoint** license. Microsoft 365 E5 or a Defender for Endpoint trial both work.
- Do all of this on a throwaway lab VM, never on a machine you care about.

---

## Part A — Onboard the VM

**1. Choose the onboarding method.** In the Defender portal go to **Settings → Endpoints → Device management → Onboarding**. Set the operating system to **Windows 10 and 11** and the deployment method to **Local Script (for up to 10 devices)**.

<p align="center"><a href="images/03-mde-onboarding-page.png"><img src="images/03-mde-onboarding-page.png" alt="Settings &gt; Endpoints &gt; Onboarding: Windows 10 and 11, Local Script" width="900"></a><br><sub><em>Settings &gt; Endpoints &gt; Onboarding: Windows 10 and 11, Local Script</em></sub></p>

**2. Download the package.** Click **Download onboarding package**. The same page has a **Run a detection test** step for later.

<p align="center"><a href="images/04-mde-download-onboarding-package.png"><img src="images/04-mde-download-onboarding-package.png" alt="Onboarding page: Download onboarding package and Run a detection test" width="640"></a><br><sub><em>Onboarding page: Download onboarding package and Run a detection test</em></sub></p>

**3. Copy it to the VM.** Connect to the VM over RDP and copy the downloaded zip across. Unzip it to get `WindowsDefenderATPLocalOnboardingScript.cmd`. (The VM's address in the RDP title bar is blurred in all screenshots.)

<p align="center"><a href="images/05-rdp-vm-desktop.png"><img src="images/05-rdp-vm-desktop.png" alt="RDP session open on the VM desktop (VM address blurred)" width="784"></a><br><sub><em>RDP session open on the VM desktop (VM address blurred)</em></sub></p>

**4. Run the script as administrator.** Right-click the script and **Run as administrator**. Windows shows an *Open File - Security Warning*; click **Run**. When asked, press **Y** to confirm.

<p align="center"><a href="images/06-onboarding-script-security-warning.png"><img src="images/06-onboarding-script-security-warning.png" alt="Open File - Security Warning for WindowsDefenderATPLocalOnboardingScript.cmd" width="900"></a><br><sub><em>Open File - Security Warning for WindowsDefenderATPLocalOnboardingScript.cmd</em></sub></p>

<p align="center"><a href="images/07-onboarding-script-prompt-b.png"><img src="images/07-onboarding-script-prompt-b.png" alt="The script waiting for the Y/N confirmation" width="900"></a><br><sub><em>The script waiting for the Y/N confirmation</em></sub></p>

<p align="center"><a href="images/08-onboarding-script-running.png"><img src="images/08-onboarding-script-running.png" alt="The script running with sufficient privileges" width="900"></a><br><sub><em>The script running with sufficient privileges</em></sub></p>

**5. Wait for the success message.** *Successfully onboarded machine to Microsoft Defender for Endpoint.*

<p align="center"><a href="images/09-onboarding-script-finished.png"><img src="images/09-onboarding-script-finished.png" alt="The script finished: Successfully onboarded machine" width="900"></a><br><sub><em>The script finished: Successfully onboarded machine</em></sub></p>

<details>
<summary>A second capture of the same run (prompt and success message)</summary>

<p align="center"><a href="images/01-onboarding-script-confirm-prompt.png"><img src="images/01-onboarding-script-confirm-prompt.png" alt="Local onboarding script asking Press (Y) to confirm" width="900"></a><br><sub><em>Local onboarding script asking Press (Y) to confirm</em></sub></p>

<p align="center"><a href="images/02-onboarding-script-success.png"><img src="images/02-onboarding-script-success.png" alt="Onboarding script output: Successfully onboarded machine to Microsoft Defender for Endpoint" width="900"></a><br><sub><em>Onboarding script output: Successfully onboarded machine to Microsoft Defender for Endpoint</em></sub></p>

</details>

**6. Confirm in the portal.** After 10 to 20 minutes open **Assets → Devices** and filter **Onboarding status = Onboarded**. The VM appears as a Windows workstation.

<p align="center"><a href="images/10-devices-vm-honepot-onboarded.png"><img src="images/10-devices-vm-honepot-onboarded.png" alt="Devices list filtered to Onboarding status Onboarded: the VM, Windows workstation" width="900"></a><br><sub><em>Devices list filtered to Onboarding status Onboarded: the VM, Windows workstation</em></sub></p>

**7. Optional: run Microsoft's detection test.** Copy the command from the **Run a detection test** step and paste it into an *elevated* Command Prompt on the VM.

<p align="center"><a href="images/11-rdp-detection-test-command.png"><img src="images/11-rdp-detection-test-command.png" alt="Elevated Command Prompt on the VM with the Defender detection-test command (VM address blurred)" width="900"></a><br><sub><em>Elevated Command Prompt on the VM with the Defender detection-test command (VM address blurred)</em></sub></p>

---

## Part B — Trigger and read an alert (EICAR)

The **EICAR** file is a harmless text string that every antivirus treats as malware, so it is the standard way to produce a real detection safely.

**8. Download the EICAR file** on the VM from https://secure.eicar.org/eicar.com.txt (a plain page containing the test string).

<p align="center"><a href="images/12-eicar-test-file-download.png"><img src="images/12-eicar-test-file-download.png" alt="Browser page secure.eicar.org/eicar.com.txt showing the EICAR test string" width="900"></a><br><sub><em>Browser page secure.eicar.org/eicar.com.txt showing the EICAR test string</em></sub></p>

**9. Find the alert.** Go to **Incidents & alerts → Alerts**. The alert `'EICAR_Test_File' malware was prevented` has severity **Informational**, detection source **Antivirus**, status *Prevented*. In this unified portal the Sentinel `Brute Force Alert` alerts from [Project 1](../01-sentinel-honeypot/README.md) appear in the same list.

<p align="center"><a href="images/13-alerts-eicar-prevented.png"><img src="images/13-alerts-eicar-prevented.png" alt="Alerts list: &#x27;EICAR_Test_File&#x27; malware was prevented, with the Sentinel Brute Force Alert alerts below (tenant ID blurred)" width="900"></a><br><sub><em>Alerts list: &#x27;EICAR_Test_File&#x27; malware was prevented, with the Sentinel Brute Force Alert alerts below (tenant ID blurred)</em></sub></p>

**10. Read the process tree.** Open the alert and its **Alert story → Process tree**. It shows how the file arrived: `userinit.exe → explorer.exe → msedge.exe`, then *msedge.exe created file `eicar.com.txt`* flagged as malware, then the alert itself.

<p align="center"><a href="images/14-alert-story-process-tree.png"><img src="images/14-alert-story-process-tree.png" alt="Alert story, process tree: msedge.exe created file eicar.com.txt, then the EICAR alert (tenant ID blurred)" width="900"></a><br><sub><em>Alert story, process tree: msedge.exe created file eicar.com.txt, then the EICAR alert (tenant ID blurred)</em></sub></p>

<p align="center"><a href="images/15-alert-story-process-tree-2.png"><img src="images/15-alert-story-process-tree-2.png" alt="The process tree further down, with the related eicar.com.txt files" width="900"></a><br><sub><em>The process tree further down, with the related eicar.com.txt files</em></sub></p>

---

## Part C — A custom detection: encoded PowerShell

Attackers often pass PowerShell a Base64-encoded command (`-enc`) to hide what it does. That makes `-enc` a good, simple detection.

**11. Run a harmless encoded command on the VM** so there is something to find.

**12. Hunt for it.** Go to **Advanced hunting** and run:

```kql
DeviceProcessEvents
| where FileName =~ "powershell.exe"
| where ProcessCommandLine has "-enc"
| project Timestamp, DeviceName, AccountName, ProcessCommandLine
```

My result (last 48 hours): **2 items** on the VM, account `tyrese` (the VM's local user), both `powershell.exe -enc …` on 4 Oct 2026 at 2:37 PM and 2:38 PM.

<p align="center"><a href="images/16-hunting-encoded-powershell.png"><img src="images/16-hunting-encoded-powershell.png" alt="Advanced hunting: encoded PowerShell on the VM, 2 items (tenant ID blurred)" width="900"></a><br><sub><em>Advanced hunting: encoded PowerShell on the VM, 2 items (tenant ID blurred)</em></sub></p>

**13. Create the detection rule.** Open the **⋯ / Create detection rule** menu on the query.

<p align="center"><a href="images/17-hunting-create-detection-rule-menu.png"><img src="images/17-hunting-create-detection-rule-menu.png" alt="Advanced hunting: the query with 2 results and the Create detection rule menu" width="640"></a><br><sub><em>Advanced hunting: the query with 2 results and the Create detection rule menu</em></sub></p>

**14. General.** Name `Suspicious Encoded PowerShell`, description *Detects PowerShell launched with -enc, commonly used to obscure malicious commands*, frequency **Continuous (NRT)**.

<p align="center"><a href="images/18-custom-detection-general.png"><img src="images/18-custom-detection-general.png" alt="Custom detection wizard, General: name, description, rule query and frequency" width="900"></a><br><sub><em>Custom detection wizard, General: name, description, rule query and frequency</em></sub></p>

**15. Severity, MITRE and guidance.** Severity **Medium**, tactic **Execution → T1059 Command and Scripting Interpreter**. In *Recommended actions* tell the responder what to do: *Review the decoded PowerShell command line (decode from Base64) to determine intent. If malicious, isolate the device immediately and disable the associated account. If benign, close as false positive and consider tuning this rule.*

<p align="center"><a href="images/19-custom-detection-mitre.png"><img src="images/19-custom-detection-mitre.png" alt="Custom detection wizard: severity Medium, MITRE Execution T1059, recommended actions" width="900"></a><br><sub><em>Custom detection wizard: severity Medium, MITRE Execution T1059, recommended actions</em></sub></p>

**16. Alert settings.** Give the alert a title (mine is `Encoded PowerShell command executed`) and description, then map the entities **Device** and **Process** so the alert is tied to the right assets.

<p align="center"><a href="images/20-custom-detection-alert-settings-empty.png"><img src="images/20-custom-detection-alert-settings-empty.png" alt="Alert settings: the alert title and description fields" width="900"></a><br><sub><em>Alert settings: the alert title and description fields</em></sub></p>

<p align="center"><a href="images/21-custom-detection-alert-settings.png"><img src="images/21-custom-detection-alert-settings.png" alt="Alert settings: the alert title and description filled in" width="900"></a><br><sub><em>Alert settings: the alert title and description filled in</em></sub></p>

<p align="center"><a href="images/22-custom-detection-entity-mapping.png"><img src="images/22-custom-detection-entity-mapping.png" alt="Entity mapping: Device and Process" width="900"></a><br><sub><em>Entity mapping: Device and Process</em></sub></p>

**17. Check that it fired.** On the device page, **Incidents and alerts** shows the incident `Encoded PowerShell command executed` (incident 39, severity Medium).

<p align="center"><a href="images/23-device-incidents-alerts-encoded-powershell.png"><img src="images/23-device-incidents-alerts-encoded-powershell.png" alt="Device page, Incidents and alerts: incident &quot;Encoded PowerShell command executed&quot; and the response actions menu" width="900"></a><br><sub><em>Device page, Incidents and alerts: incident &quot;Encoded PowerShell command executed&quot; and the response actions menu</em></sub></p>

---

## Part D — Respond: isolate, scan, verify, release

**18. Contain.** On the device page open the **⋯** menu and choose **Isolate device**, add a comment and confirm. Isolation cuts the machine off from the network (it keeps its link to Defender) so a possible attacker cannot move or call out. I used the comment `powershell command executed`.

<p align="center"><a href="images/24-device-actions-menu.png"><img src="images/24-device-actions-menu.png" alt="Device page: the actions menu with Run antivirus scan, Collect investigation package and Isolate device" width="900"></a><br><sub><em>Device page: the actions menu with Run antivirus scan, Collect investigation package and Isolate device</em></sub></p>

The device header changes to **Isolated** and **Last action details** shows *Device Isolation, Completed*, submitted 4 Oct 2026 at 3:34 PM as a *Manual device action*.

<p align="center"><a href="images/25-device-isolation-completed.png"><img src="images/25-device-isolation-completed.png" alt="Device page: Active, Isolated; last action Device Isolation, Completed (submitter blurred)" width="900"></a><br><sub><em>Device page: Active, Isolated; last action Device Isolation, Completed (submitter blurred)</em></sub></p>

**19. Remediate while isolated.** Isolation only contains the machine; it fixes nothing. Choose **Run antivirus scan**. The dialog defaults to **Quick Scan**; the Action center shows that I submitted a **full scan**.

<p align="center"><a href="images/26-device-run-antivirus-scan.png"><img src="images/26-device-run-antivirus-scan.png" alt="Run antivirus scan dialog: Quick Scan or Full Scan (submitter blurred)" width="900"></a><br><sub><em>Run antivirus scan dialog: Quick Scan or Full Scan (submitter blurred)</em></sub></p>

**20. Verify in the Action center.** **Action center → History** lists both actions on the VM, *Start antivirus scan* and *Isolate device*.

<p align="center"><a href="images/27-action-center-history.png"><img src="images/27-action-center-history.png" alt="Action center History: Start antivirus scan and Isolate device on the VM (user blurred)" width="900"></a><br><sub><em>Action center History: Start antivirus scan and Isolate device on the VM (user blurred)</em></sub></p>

The device's Action center panel shows the scan **successfully triggered** (full scan, 4 Oct 2026 at 3:48 PM). It also carries a reminder: *"For submitted actions to take effect, device must be connected to the network."*

**21. Release from isolation** only after the scan is done and you are satisfied the host is clean: **⋯ → Release from isolation → confirm.**

<p align="center"><a href="images/28-device-release-from-isolation-menu.png"><img src="images/28-device-release-from-isolation-menu.png" alt="The actions menu with Release from isolation" width="900"></a><br><sub><em>The actions menu with Release from isolation</em></sub></p>

<p align="center"><a href="images/29-action-center-scan-and-release.png"><img src="images/29-action-center-scan-and-release.png" alt="Action center: antivirus scan triggered and &quot;Release from isolation completed&quot; (4 Oct 2026, 4:05 PM; user blurred)" width="640"></a><br><sub><em>Action center: antivirus scan triggered and &quot;Release from isolation completed&quot; (4 Oct 2026, 4:05 PM; user blurred)</em></sub></p>

**What the Action center recorded**

| Action | Submitted (4 Oct 2026) | Result |
|---|---|---|
| Isolate device | 3:34 PM | Completed |
| Full antivirus scan | 3:48 PM | Successfully triggered |
| Release from isolation | 4:05 PM | Completed |

---

## Findings

- The VM reports to Defender for Endpoint, and Sentinel and Defender alerts now sit in one queue.
- The EICAR download was **prevented** by Defender Antivirus and its process tree traces it to `msedge.exe`.
- A custom detection for `powershell -enc` fired on my own test command and opened incident 39 on the honeypot.
- The full response (isolate, scan, verify, release) took about 30 minutes in the lab, according to the Action center timestamps.

## Remediation

The response actions above are the remediation for this project:

1. **Contain:** isolate the device.
2. **Eradicate / sweep:** run a full antivirus scan while it is isolated.
3. **Verify:** confirm both actions in the Action center before moving on.
4. **Recover:** release from isolation.

If the encoded command had been **malicious**, the recommended response goes further:

- **Decode** the Base64 command line to see what it does, and **collect an investigation package** from the device menu.
- **Disable the associated account** and reset its credentials (the rule's recommended actions say this).
- Look for **persistence** (new services, scheduled tasks, run keys) and for other devices that ran the same command.
- Only then release from isolation, or rebuild the machine if you cannot prove it is clean.

## Skills shown

Defender for Endpoint onboarding · EDR alert triage and process-tree reading · advanced hunting (KQL on `DeviceProcessEvents`) · custom detection rules with MITRE mapping · incident response actions (isolate, scan, release) · using the Action center as an audit trail

---

⬅️ [Project 6](../06-threat-intelligence/README.md) · [Main README](../README.md) · ➡️ [Project 8 — Splunk](../08-splunk-siem/README.md)
