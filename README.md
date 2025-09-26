# WN10-SO-000245
# 🛡️ Vulnerability Management Lab – WN10-SO-000245

**Title:** User Account Control approval mode for the built-in Administrator must be enabled  
**STIG ID:** WN10-SO-000245  
**Compliance Frameworks:** DISA STIG, HIPAA, NIST 800-53, PCI DSS  
**Lab Type:** Vulnerability Simulation, Detection, Remediation, and Verification  
**Tools Used:** Azure, Windows 10, PowerShell, Tenable.sc / Nessus

---

## 📋 Lab Objectives

This lab demonstrates the full vulnerability lifecycle for **WN10-SO-000245**, which mandates that **User Account Control (UAC) approval mode** is enabled for the built-in Administrator account. You'll:

- Provision a Windows 10 VM in Azure  
- Simulate a STIG violation by disabling approval mode  
- Use Tenable for credentialed STIG scanning  
- Remediate the misconfiguration using PowerShell  
- Perform post-remediation scanning to confirm compliance

---

## 📁 Table of Contents

1. [Azure VM Setup](#azure-vm-setup)  
2. [Vulnerability Simulation](#vulnerability-simulation)  
3. [Tenable Scan Configuration](#tenable-scan-configuration)  
4. [Initial Vulnerability Scan](#initial-vulnerability-scan)  
5. [Remediation via PowerShell](#remediation-via-powershell)  
6. [Post-Remediation Verification](#post-remediation-verification)  
7. [Security Rationale](#security-rationale)  
8. [Appendix: PowerShell Commands](#appendix-powershell-commands)

---

## ☁️ Azure VM Setup

### 🔹 1. VM Provisioning in Azure

| Setting              | Value                      |
|----------------------|----------------------------|
| VM Name              | `Win10-STIGLab-UACAdmin`   |
| OS Image             | Windows 10 Pro (Gen 2)     |
| VM Size              | Standard D2s v3            |
| Resource Group       | `vm-lab-uac-admin`         |
| Region               | Your preferred region      |

### 🔹 2. Credential Requirements

> ⚠️ **Do NOT use weak or default credentials** like `labuser / Cyberlab123!`  
> ✅ Use strong, unique, and secured passwords that meet complexity policies.

### 🔹 3. Network Security Group (NSG)

- **Inbound Rules**:
  - ✅ Allow: RDP (TCP 3389), WinRM (TCP 5985) if required
  - ❌ Deny all other public ports for security

### 🔹 4. Local VM Configuration

#### Disable Windows Firewall (lab only)
- Open `wf.msc`
- Disable Domain, Private, and Public profiles

#### Allow Remote PowerShell Access
```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force
```

---

## ⚠️ Vulnerability Simulation

### 🔸 Vulnerability Summary

The built-in Administrator account should **run in UAC approval mode** to prevent silent elevation of privileges. Disabling this increases the risk of privilege escalation.

### 🔸 Simulate the Vulnerability

```powershell
# Simulate misconfiguration (non-compliant UAC setting)
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "FilterAdministratorToken" -Value 0 -Type DWord
```

> `0` = Approval mode **disabled** (non-compliant)  
> `1` = Approval mode **enabled** (compliant)

📸 **Screenshot Placeholder:** `Screenshot_01_UAC_Admin_Vulnerability_Config_PowerShell.png`

---

## 🔍 Tenable Scan Configuration

### 🔸 Template: **Advanced Network Scan**

#### ✅ Basic Settings
- Scan Name: `STIG Scan – Win10 UAC Admin`
- Target IP: Azure VM Public IP

#### ✅ Discovery Settings
- Ping remote host
- TCP Full Connect Scan
- SMB/NetBIOS scan enabled

#### ✅ Assessment Settings
- Use authenticated scan with local administrator credentials
- Enable:
  - Remote Registry
  - Admin Shares
  - Server Service
- Thorough scan mode enabled

#### ✅ Compliance Checks
- Audit File:  
  `DISA STIG – Microsoft Windows 10 v3r4.audit`

---

## 🧪 Initial Vulnerability Scan

After the scan completes, review the Tenable findings:

| STIG Control | WN10-SO-000245 |
|--------------|----------------|
| Status       | ❌ **Fail**     |
| Detected     | `FilterAdministratorToken = 0` |
| Required     | `FilterAdministratorToken = 1` |

📸 **Screenshot Placeholder:** `Screenshot_02_Tenable_Vuln_Finding_BeforeFix.png`

---

## 🛠️ Remediation via PowerShell

### 🔸 Apply Compliant Configuration

```powershell
# Remediate: Enable UAC approval mode for built-in Administrator
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "FilterAdministratorToken" -Value 1 -Type DWord
```

> This enforces UAC approval mode for the built-in Administrator account.  
> A restart is recommended after making this change.

📸 **Screenshot Placeholder:** `Screenshot_03_PowerShell_Remediation_Applied.png`

---

## 🔁 Post-Remediation Verification

### 🔸 Manual Registry Verification

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "FilterAdministratorToken"
```

**Expected Output:**
```
FilterAdministratorToken : 1
```

### 🔸 Re-run Tenable Scan

| STIG Control | WN10-SO-000245 |
|--------------|----------------|
| Status       | ✅ **Pass**     |
| Value        | `FilterAdministratorToken = 1` |

📸 **Screenshot Placeholder:** `Screenshot_04_Tenable_AfterRemediation_Pass.png`

---

## 🔐 Security Rationale

### Why This Matters

When the built-in Administrator account runs without UAC approval mode, any application can execute with full administrative privileges without elevation prompts. This configuration:

- Undermines least privilege principles  
- Enables stealth privilege escalation  
- Weakens defense against malware and insider threats

### Compliance Alignment

| Standard       | Control / Requirement                             |
|----------------|----------------------------------------------------|
| **DISA STIG**  | WN10-SO-000245                                     |
| **NIST 800-53**| AC-6 – Least Privilege                             |
| **HIPAA**      | §164.308(a)(4)(ii)(B) – Access controls            |
| **PCI DSS**    | 7.1.2 – Assign privileges based on roles           |

---

## 🧼 Post-Lab Cleanup

After completing the lab:

- 🔁 Restart the VM to fully apply registry changes  
- 🧹 Delete resource group to remove Azure assets:

```bash
az group delete --name vm-lab-uac-admin --yes --no-wait
```

- 🚫 Revoke or rotate any temporary credentials used during scanning

---

## 📎 Appendix: PowerShell Commands

| Action                  | Command |
|-------------------------|---------|
| Simulate vulnerability  | `Set-ItemProperty -Path HKLM:\...\System -Name FilterAdministratorToken -Value 0` |
| Remediate vulnerability | `Set-ItemProperty -Path HKLM:\...\System -Name FilterAdministratorToken -Value 1` |
| Verify registry value   | `Get-ItemProperty -Path HKLM:\...\System -Name FilterAdministratorToken` |
| Enable remote PowerShell| `Set-ItemProperty -Path HKLM:\...\System -Name LocalAccountTokenFilterPolicy -Value 1` |

---

✅ **Lab Complete**  
This completes the full vulnerability management lifecycle for `WN10-SO-000245`. All steps were executed in a secure, repeatable lab using Tenable and PowerShell on Azure infrastructure.

For more STIG compliance labs, see the `/labs/` directory in this repository.
