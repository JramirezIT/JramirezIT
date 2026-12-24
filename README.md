<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Jose Ramirez, Systems Engineer. A PowerShell window moves four sample users from different domains to one main domain." src="assets/header-light.svg" width="100%">
</picture>

I'm a systems engineer with 12 years in healthcare, legal, manufacturing and managed-services IT. I build and secure Microsoft 365 environments, move companies off old file servers, and write scripts so the same problem doesn't need fixing twice.

**Contact:** [jose.ramirez.131@outlook.com](mailto:jose.ramirez.131@outlook.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="12 years in IT. 250+ endpoints on zero-touch Intune. About 98% compliant with CIS baselines. 40+ sites moved to SharePoint Online." src="assets/stats-light.svg" width="100%">
</picture>

## My favorite scripts

### Many company domains into one

When a company grows by buying others, one Microsoft 365 tenant can end up with people signing in under many different domains, with a mess of aliases behind them. This script moves everyone to one main domain without breaking their email. It is a rebuilt, general version of one I wrote and used at work.

It works in four steps:

1. **Search** every person's sign-in name and aliases, plus every group and contact address in the tenant.
2. **Pick** the right address for each person, and flag clashes, such as two people named Sam from different companies.
3. **Move** the primary address and sign-in name, and keep all the others as aliases so email keeps flowing.
4. **Report** every old and new value to a CSV, which can also undo the run.

This is the part that picks the right address:

```powershell
foreach ($address in $preferred) {
    if ($onMainDomain -contains $address) { return $address }
}
if ($onMainDomain.Count -eq 1) { return $onMainDomain[0] }
if ($onMainDomain.Count -eq 0) { return $preferred[0] }
# Several main-domain addresses and no clear match: return nothing, so a person decides.
```

[**Read the full script**](https://github.com/JramirezIT/powershell-admin-toolkit/blob/main/EntraID/Set-TenantPrimaryDomain.ps1) · [**See its tests**](https://github.com/JramirezIT/powershell-admin-toolkit/blob/main/tests/Toolkit.Tests.ps1)

### Hands-off Autopilot enrollment

This one was a game changer for a live Intune rollout of 250+ endpoints. It reads a PC's hardware ID and registers it with Windows Autopilot, with nobody signing in or typing anything. Intune then handles the setup.

At work I used and adapted [David Brook's unattended script](https://euc365.com/post/enrol-devices-to-autopilot-unattended/). The separate version in my toolkit adds three things:

- **A whole list at once**, from a CSV of new PCs.
- **Certificate sign-in**, so no password sits in the script.
- **A real result for every PC**, so a failed one is not missed.

```powershell
.\Register-AutopilotDevice.ps1 -CsvPath .\new-laptops.csv -GroupTag Sales
```

[**Read the full script**](https://github.com/JramirezIT/powershell-admin-toolkit/blob/main/Endpoint/Register-AutopilotDevice.ps1)

## Projects

| Project | What it does |
|---|---|
| [**powershell-admin-toolkit**](https://github.com/JramirezIT/powershell-admin-toolkit) | Manages users, groups, PCs and mailboxes in Entra ID, Active Directory, Intune and Exchange Online |
| [**windows-policy-toolkit**](https://github.com/JramirezIT/windows-policy-toolkit) | Turns off OneDrive and the Microsoft Store with Group Policy or SCCM |
| [**files-com-batch-sync**](https://github.com/JramirezIT/files-com-batch-sync) | Runs scheduled uploads and downloads in batch, with retries, logging, locking and exit codes |
| [**migration-runbook**](https://github.com/JramirezIT/migration-runbook) | Walks through a Microsoft 365 or file server migration, from discovery to handover |

## Work I've done

**Cloud and identity**
- Automated Intune enrollment, configuration, app deployment and compliance fixes in PowerShell
- Moved file servers to SharePoint Online with no downtime at cutover, and SharePoint, OneDrive and file shares into Box with no data lost
- Replaced standing admin access with time-limited activation through Entra Privileged Identity Management
- Converted databases from Actian Zen to PostgreSQL, including cloud cutovers

**Windows, servers and deployment**
- Locked down company PCs with Group Policy, including OneDrive, the Microsoft Store and security baselines
- Built and deployed Windows images with MDT, and configured DHCP for network boot
- Managed PCs with SCCM device collections, and patched them with WSUS
- Monitored servers with SCOM, and moved it to TLS 1.2
- Scripted bulk Active Directory accounts, DNS backups, old profile cleanup and offline RSAT installs

See [the scripts behind this work](#how-i-got-here).

## Tools I work with

| Area | Tools |
|---|---|
| **Microsoft 365** | Exchange Online, SharePoint Online, OneDrive, Teams and Teams Phone, Purview |
| **Endpoint** | Intune, SCCM, MDT, Windows, macOS, iOS, NinjaOne |
| **Identity** | Entra ID, Active Directory, Conditional Access, MFA, SSO, PIM, Group Policy |
| **Servers and network** | Windows Server, Hyper-V, WSUS, SCOM, DNS, DHCP, VPN, Citrix, SonicWall, Meraki |
| **Security** | Microsoft Defender, SentinelOne, Sophos, ThreatLocker, CIS baselines |
| **Automation and data** | PowerShell, batch, Microsoft Graph API, Power Automate, PostgreSQL, SQL |
| **Migrations** | BitTitan, Box Shuttle, tenant-to-tenant, file server to cloud |

## How I got here

I got ahead in IT by following [BTNHD](https://github.com/btnhd/BTNHD) on YouTube and GitHub, then putting those scripts to work, mostly at managed service providers. I've used almost all of them on the job. BTNHD wrote these. The projects above are separate.

| Work | BTNHD scripts I've used |
|---|---|
| **Windows imaging** | [MDT deployment rules](https://github.com/btnhd/BTNHD/blob/master/MDT/BTNHD_customsettings_TEMPLATE.txt), [Create a WIM image](https://github.com/btnhd/BTNHD/blob/master/Create%20WIM%20script/create_WIM.ps1), [Remove apps from a Windows ISO](https://github.com/btnhd/BTNHD/blob/master/PowerShell/Remove%20Apps%20from%20Windows%20ISO%20Image.ps1), [DHCP for network boot](https://github.com/btnhd/BTNHD/blob/master/PowerShell/DHCP%20-%20Configure%20PXE%20for%20WDS%20Server.ps1) |
| **SCCM and WSUS** | [Edge device collection](https://github.com/btnhd/BTNHD/blob/master/Create%20Microsoft%20Edge%20Device%20Collection%20in%20SCCM%20Query.sql), [WSUS database fix](https://github.com/btnhd/BTNHD/blob/master/PowerShell/Server%20-%20WSUS%20Post%20Deployment%20Database%20Fix.ps1) |
| **SCOM** | [Server prerequisites](https://github.com/btnhd/BTNHD/blob/master/SCOM/Install-WindowsFeatures.ps1), [Move to TLS 1.2](https://github.com/btnhd/BTNHD/blob/master/SCOM/Invoke-EnforceSCOMTLS1.2.ps1) |
| **Active Directory and DNS** | [Bulk user creation](https://github.com/btnhd/BTNHD/blob/master/PowerShell/Create%20Multiple%20AD%20Users/AD%20-%20Create%20Multiple%20AD%20User%20with%20Spreadsheet.ps1), [Group members](https://github.com/btnhd/BTNHD/blob/master/PowerShell/AD%20-%20Get%20Members%20from%20a%20Group.ps1), [DNS backup](https://github.com/btnhd/BTNHD/blob/master/PowerShell/DNS%20-%20Backup%20DNS%20Records.ps1) |
| **Company PCs** | [Old profile cleanup](https://github.com/btnhd/BTNHD/blob/master/PowerShell/Workstation%20-%20Remove%20User%20Profiles%20with%20Excluded%20List%20Provided.ps1), [Local admin password change](https://github.com/btnhd/BTNHD/blob/master/PowerShell/Workstation%20-%20Change%20Local%20Administrator%20Password.ps1), [Offline RSAT install](https://github.com/btnhd/BTNHD/blob/master/PowerShell/RSAT%20Offline/Install-RSAT-Offline.ps1) |
