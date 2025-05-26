# Target Acquisition

Target acquisition through PsMapExec is utilized through ADSI Searcher. As long as you are operating from a domain joined system as a domain user account, no issues should be encountered when acquiring targets.

By default only enabled Active Directory computer accounts are populated into the target list.

IP Address targeting and CIDR ranges are supported but are less preferred than using ADSI methods.

### Syntax

```
PsMapExec [Method] -Targets [Targets] -Domain [Domain]
```

The following parameters are supported for `-Targets`

```powershell
# Grabs all workstations and Servers and Domain Controllers from the domain
PsMapExec SMB -Targets All -Domain Security.local

# Grabs all servers from the domain
PsMapExec SMB -Targets Servers -Domain Security.local

# Grabs only Domain Controllers from the domain
PsMapExec SMB -Targets DCs -Domain Security.local

# Grabs only workstations from the domain
PsMapExec SMB -Targets Workstations -Domain Security.local

# Set the target values to a defined computer name
PsMapExec SMB -Targets DC01.Security.local -Domain Security.local

# Wildcard selection
PsMapExec SMB -Targets SRV0* -Domain Security.local

# Gather targets from file 
PsMapExec SMB -Targets C:\Targets.txt -Domain Security.local

# Single IP Address
PsMapExec SMB -Targets 192.168.56.11 -Domain Security.local

# CIDR Range
PsMapExec SMB -Targets 192.168.56.0/24 -Domain Security.local
```