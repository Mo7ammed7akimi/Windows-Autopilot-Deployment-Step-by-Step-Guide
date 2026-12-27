# Windows Autopilot Deployment Scenarios: Step-by-Step Guide
 
> Last reviewed: December 2026. Intune menu names and feature support change often, so check [Microsoft Learn](https://learn.microsoft.com/en-us/autopilot/) before a production rollout.
 
## Contents
 
1. [Choose a scenario](#1-choose-a-scenario)
2. [Prerequisites](#2-prerequisites)
3. [Common setup](#3-common-setup-classic-autopilot)
4. [User-driven mode](#4-user-driven-mode)
5. [Pre-provisioning](#5-pre-provisioning)
6. [Self-deploying mode](#6-self-deploying-mode)
7. [Existing devices](#7-autopilot-for-existing-devices)
8. [Autopilot Reset](#8-autopilot-reset)
9. [Device preparation](#9-windows-autopilot-device-preparation)
10. [Troubleshooting](#10-troubleshooting)
11. [References](#11-references)
 
## 1. Choose a scenario
 
| Scenario | Best for | Join type |
|---|---|---|
| User-driven | Devices assigned to one person | Entra or hybrid |
| Pre-provisioning | IT or a partner prepares devices before handover | Entra or hybrid |
| Self-deploying | Kiosks, signage, shared devices | Entra only |
| Existing devices | Reinstalling Windows on PCs not yet in Autopilot | Entra or hybrid |
| Autopilot Reset | Returning a managed device to a business-ready state | Entra only |
| Device preparation | Newer Windows 11 flow; Windows 365 Cloud PCs | Entra only |
 
```mermaid
flowchart TD
    A{Device already managed<br/>and needs a reset?} -->|Yes| R[Autopilot Reset]
    A -->|No| B{Needs a Windows reinstall<br/>via Configuration Manager?}
    B -->|Yes| E[Existing devices]
    B -->|No| C{Has a primary user?}
    C -->|No| S[Self-deploying]
    C -->|Yes| D{Prepare before handover?}
    D -->|Yes| P[Pre-provisioning]
    D -->|No| F{Entra join only, Windows 11,<br/>no hash registration wanted?}
    F -->|Yes| DP[Device preparation]
    F -->|No| U[User-driven]
```
 
> Microsoft recommends Microsoft Entra join for new devices. Use hybrid join only where a legacy dependency requires it.
 
## 2. Prerequisites
 
- A supported Windows edition and version (Pro, Enterprise, or Education). Windows 11 is recommended and is required for device preparation.
- Microsoft Intune and Microsoft Entra ID licensing that includes automatic MDM enrollment (Entra ID P1 or a suite containing it).
- Automatic enrollment enabled: **Entra ID > Mobility (MDM and WIP) > Microsoft Intune**.
- Users permitted to join devices to Microsoft Entra ID.
- Network access to the [required endpoints](https://learn.microsoft.com/en-us/autopilot/requirements).
- TPM 2.0 with attestation support for pre-provisioning and self-deploying.
 
## 3. Common setup (classic Autopilot)
 
Sections 4–7 build on these steps.
 
### 3.1 Register devices

Before a device can go through Windows Autopilot, its 4K hardware hash must be registered in the Microsoft Intune tenant. Select the registration method that fits the procurement and deployment workflow.

#### Method 1: OEM or Reseller Registration (Recommended for New Orders)

For bulk purchases from authorized hardware vendors (Dell, HP, Lenovo, Microsoft, or CSP resellers), the vendor can register devices directly into the tenant prior to shipment:

1. Provide the vendor with the **Microsoft Entra Tenant ID** and **Primary Domain** (found in **Entra admin center > Identity > Overview**).
2. Accept the vendor's **Partner Authorization link** (`https://microsoft.com...`) using a **Global Administrator** account.
3. Optionally specify a **Group Tag** (e.g., `Kiosk`, `Sales`) on the purchase order so devices are automatically categorized upon upload.

> **Note:** Vendor registration access can be reviewed or revoked anytime under **Microsoft 365 admin center > Settings > Partner relationships**.

> **Note:** Deregister Returned Devices: If you return a defective batch of laptops, the vendor can remove those specific hardware records from your Autopilot list.
 
#### Method 2: Manual Hardware Hash Collection (PowerShell)

For testing, virtual machines, or small batches of unboxed devices, collect the hardware hash locally using Microsoft's official script from an elevated PowerShell session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
Install-Script -Name Get-WindowsAutopilotInfo -Force

# Option A: Export to CSV, then import manually in Intune
Get-WindowsAutopilotInfo -OutputFile .\AutopilotHWID.csv

# Option B: Upload directly to Intune (prompts for Intune/Global Admin sign-in)
Get-WindowsAutopilotInfo -Online

# Optional: Include -GroupTag with either option for dynamic group sorting
Get-WindowsAutopilotInfo -OutputFile .\AutopilotHWID.csv -GroupTag "Kiosk"
```

##### Capturing Hashes at OOBE (New Unboxed Devices)

If a new device is already at the initial Windows setup screen (OOBE), capture the hash directly from OOBE without completing local account setup:

1. Save the script to a USB drive beforehand:
   ```powershell
   Save-Script -Name Get-WindowsAutopilotInfo -Path D:\
   ```
2. At the OOBE region selection screen, press **`Shift + F10`** (or **`Fn + Shift + F10`**) to open Command Prompt.
3. Launch PowerShell and append each device's hash to a single CSV on the USB drive:
   ```powershell
   powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   D:\Get-WindowsAutopilotInfo.ps1 -OutputFile D:\AutopilotHWID.csv -Append
   ```
4. Shut down the device (`shutdown /s /t 0`) until its Autopilot profile is assigned in Intune.

##### Importing the CSV into Intune

1. In the Microsoft Intune admin center, navigate to **Devices > Windows > Enrollment > Windows Autopilot > Devices > Import**.
2. Select the `.csv` file and click **Import** (processing typically takes 5–15 minutes).

> **Warning:** Hardware hash CSV files contain sensitive device identifiers. Do not commit hardware hash CSV files to this repository. Add `*HWID*.csv` to `.gitignore` and delete local copies after import.

#### Method 3: Convert Existing Intune-Managed Devices

For corporate Windows 10/11 devices already enrolled in Intune that will be wiped and redeployed via Autopilot:

1. Open the **Autopilot Deployment Profile** in Intune.
2. Set **Convert all targeted devices to Autopilot** to **Yes**.
3. Assign the profile to a security group containing the existing devices; Intune harvests their hardware hashes automatically in the background within 24–48 hours.

### 3.2 Create a device group
 
Create a dynamic Entra security group with this rule:
 
```text
(device.devicePhysicalIDs -any (_ -startsWith "[ZTDId]"))
```
 
To target one group tag instead:
 
```text
(device.devicePhysicalIds -any (_ -eq "[OrderID]:Kiosk"))
```
 
### 3.3 Configure the Enrollment Status Page (ESP)
 
1. Create an ESP profile under **Windows enrollment**.
2. Enable app and profile installation progress.
3. Select only essential apps as blocking apps.
4. Set a realistic timeout and assign the profile to your group.
 
### 3.4 Create a deployment profile
 
1. Go to **Windows Autopilot > Deployment profiles > Create profile > Windows PC**.
2. Choose the settings for your scenario (below).
3. Assign the profile to your device group.
4. Wait until the device shows **Profile status: Assigned** before powering it on.
 
## 4. User-driven mode
 
**Profile settings**
 
| Setting | Value |
|---|---|
| Deployment mode | User-driven |
| Join type | Microsoft Entra joined |
| User account type | Standard |
 
**Deploy**
 
1. Complete section 3.
2. Power on the device and select region and keyboard.
3. Connect to a network.
4. The user signs in with their work account.
5. Wait for the ESP to finish.
6. Confirm the device appears as compliant in Intune.
 
**Extra steps for hybrid join**
 
1. Install the Intune Connector for Active Directory on a domain-joined server.
2. Delegate permission to create computer objects in the target OU.
3. Create a **Domain Join** configuration profile and assign it to the device group.
4. Set the deployment profile join type to **Microsoft Entra hybrid joined**.
5. Ensure the device can reach a domain controller, directly or through a supported VPN setup.
 
## 5. Pre-provisioning
 
This has two phases: a technician flow and a user flow.
 
**Profile settings:** same as user-driven, plus **Allow pre-provisioned deployment: Yes**.
 
**Technician flow**
 
1. Complete section 3.
2. Power on the device and connect it to Ethernet if possible.
3. On the first OOBE screen, press the **Windows key five times**.
4. Select **Windows Autopilot provisioning** and continue.
5. Verify the organization, profile, and assigned user, then select **Provision**.
6. On the green success screen, select **Reseal**.
 
**User flow**
 
1. The user powers on the device and connects to a network.
2. The user signs in.
3. Remaining user-targeted apps and policies apply.
 
> In lab testing, running the user flow very soon after resealing can cause issues. See the Microsoft Learn pre-provisioning page for the current timing guidance.
 
## 6. Self-deploying mode
 
**Requirements:** a physical device with TPM 2.0 attestation. Virtual machines are not suitable.
 
**Profile settings**
 
| Setting | Value |
|---|---|
| Deployment mode | Self-deploying |
| Join type | Microsoft Entra joined |
 
**Deploy**
 
1. Complete section 3.
2. Assign apps and policies to **devices**, since there is no enrolling user.
3. For kiosks, assign a kiosk (assigned access) configuration profile.
4. Power on the device with Ethernet connected.
5. Wait for provisioning to finish. With Wi-Fi only, you must select the region, keyboard, and network.
 
## 7. Autopilot for existing devices
 
This uses a Configuration Manager task sequence to install a clean copy of Windows, then hands off to Autopilot. It **erases the device**, so back up data first.
 
1. Export your user-driven profile:
 
```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
Install-Module WindowsAutopilotIntune -Scope CurrentUser
Connect-MgGraph -Scopes "DeviceManagementServiceConfig.Read.All","Organization.Read.All"
 
Get-AutopilotProfile |
  Where-Object displayName -eq "<Your profile name>" |
  ConvertTo-AutopilotConfigurationJSON |
  Out-File .\AutopilotConfigurationFile.json -Encoding ascii
```
 
2. Create a Configuration Manager package containing the JSON file.
3. Create a task sequence that deploys Windows to the existing device.
4. Add a step that copies the file to `%OSDTargetSystemDrive%\Windows\Provisioning\Autopilot\`.
5. Run **Prepare Windows for capture** (Sysprep) as the final stage.
6. Deploy the task sequence to a pilot collection, then expand.
7. The device restarts into OOBE and follows the JSON profile.
 
> The JSON method supports only user-driven profiles (Entra or hybrid join).
 
## 8. Autopilot Reset
 
Reset removes personal files, apps, and settings while keeping the device's Entra join and Intune enrollment. It does not support hybrid joined devices.
 
**Remote reset**
 
1. In Intune, go to **Devices > Windows** and select the device.
2. Select **Autopilot Reset** and confirm.
3. Keep the device powered and online until it finishes.
 
**Local reset**
 
1. In a device restrictions profile, set **Autopilot Reset** to **Allow**.
2. On the lock screen, press **Ctrl + Windows key + R**.
3. Sign in with an account that has local administrator rights.
4. Wait for the reset to finish.
 
## 9. Windows Autopilot device preparation
 
A separate, newer experience. Its user-driven mode does not require hardware hash registration.
 
**Limitations:** no hybrid join, pre-provisioning, self-deploying, or Autopilot Reset.
 
> If a device is also registered in classic Autopilot, the classic profile takes precedence unless the device is associated with your tenant through device association. To use device preparation without association, deregister the device first.
 
**User-driven steps**
 
1. Create an assigned (not dynamic) **device security group**.
2. Add the **Intune Provisioning Client** service principal (AppID `f1346770-5b25-470b-88bd-d5744ab7952c`) as an owner of that group.
3. Create a **user group** for people who will deploy devices.
4. Assign required apps and scripts to the device group. Apps must install in **System** context.
5. Go to **Windows enrollment > Windows Autopilot device preparation > Device preparation policies**.
6. Create a **User-driven** policy, then select the device group, apps, scripts, and account type.
7. Assign the policy to the user group.
8. On the device, the user signs in with their work account during OOBE.
9. Monitor progress in the device preparation deployment report.
 
**Automatic mode** is for Windows 365 Cloud PCs. Create the device preparation policy, then select it in the Cloud PC provisioning policy.
 
## 10. Troubleshooting
 
Press **Shift + F10** during OOBE to open a command prompt, if it has not been disabled.
 
```powershell
# Collect diagnostics
mdmdiagnosticstool.exe -area "Autopilot;DeviceEnrollment;DeviceProvisioning;TPM" -cab C:\Users\Public\AutopilotDiag.cab
 
# Recent Autopilot events
Get-WinEvent -LogName "Microsoft-Windows-ModernDeployment-Diagnostics-Provider/Autopilot" -MaxEvents 30
 
# Join and TPM state
dsregcmd /status
Get-Tpm
```
 
| Symptom | Check |
|---|---|
| No company branding at OOBE | Device registration, profile assignment, network access |
| ESP times out | Blocking apps, app detection rules, timeout value |
| TPM attestation fails | TPM firmware, device clock, access to vendor attestation endpoints |
| Hybrid join fails | Intune Connector health, OU permissions, domain controller line of sight |
| `0x80180014` | Enrollment restrictions, or a stale device record for self-deploying or pre-provisioning |
 
## 11. References
 
- [Windows Autopilot scenarios](https://learn.microsoft.com/en-us/autopilot/tutorial/autopilot-scenarios)
- [User-driven mode](https://learn.microsoft.com/en-us/autopilot/user-driven)
- [Pre-provisioning](https://learn.microsoft.com/en-us/autopilot/pre-provision)
- [Existing devices](https://learn.microsoft.com/en-us/autopilot/tutorial/existing-devices/existing-devices-workflow)
- [Device preparation overview](https://learn.microsoft.com/en-us/autopilot/device-preparation/overview)
- [Device preparation FAQ](https://learn.microsoft.com/en-us/autopilot/device-preparation/faq)
 
