# Overview

> This  document is for working from non-domain joined systems which have a direct line of sight to the target network. For working from non-domain joined systems that do **NOT** have a direct line of sight to the target network (e.g. working over SSH tunnel / proxifier). Please see the following Wiki page [Link](https://github.com/The-Viper-One/PsMapExec/wiki/08-%E2%80%90-Working-Over-Proxifier)


PsMapExec supports working from a non-domain joined machine. Setup is required to ensure the system can communicate correctly over the domain and through Kerberos. PsMapExec will detect when operating from a non-domain joined machine and will prompt you through a wizard to configure the system for domain communication.

## Requirements

- Running PsMapExec as a **Local Administrator** 
- Valid IP address assigned to the preferred network adapter

## Option 1: Automated Configuration
Run PsMapExec as normal and you will be prompted to be guided through a setup wizard. After completion, reboot and continue using PsMapExec.

## Option 2: Manual Configuration (PsMapExec)

```powershell
Invoke-ConfigureNetworking -Domain "sevenkingdoms.local" -Dc-ip "192.168.56.10" -DCHostName "kingslanding" -InterfaceAlias "6"
```


If you don't know the interface adapter index, use this command:
```powershell
Get-NetAdapter | Select-Object "Name", "ifIndex"
```

## After Configuration

After configuration, for best results, run PsMapExec as an administrator and ensure when running PsMapExec commands, supply the parameter ```-DomainController "kingslanding.sevenkingdoms.local"``` when running commands for best results.
> Example
```Powershell
PsMapExec LDAP -Targets [Targets]-Username "Moe" -Password "Password123" -Domain "Sevenkingdoms.local" -DomainController "kingslanding.sevenkingdoms.local"
```


## Reverting Configuration

When testing is complete, revert the non-domain joined system back to workgroup realm:

```powershell
# Run as Administrator
Set-Location "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos"
Remove-ItemProperty -Path "." -Name "Domains" -ErrorAction SilentlyContinue
Remove-ItemProperty -Path "." -Name "Realms" -ErrorAction SilentlyContinue
Set-Location "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa"
Remove-ItemProperty -Path "." -Name "DefaultDomainName" -ErrorAction SilentlyContinue
ksetup /setrealm
Write-Host "[!] Reboot required for changes to take effect" -ForegroundColor Yellow
```
