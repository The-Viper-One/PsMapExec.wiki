# Introduction

Target acquisition in PsMapExec is handled through the ADSI Searcher mechanism. As long as the tool is executed from a domain-joined machine under a valid domain user context, it should reliably enumerate targets from Active Directory.

By default, only *enabled* computer objects in Active Directory are included in the target list.

Although IP addressing and CIDR notation are supported for defining targets, ADSI-based enumeration is preferred for consistency and better integration with domain context.

### Syntax

```
PsMapExec [Method] -Targets [Targets] -Domain [Domain]
```

The `-Targets` parameter supports several input types, as demonstrated below:

```powershell
# Enumerates all workstations, servers, and domain controllers from the domain
PsMapExec SMB -Targets All -Domain Security.local

# Enumerates only servers from the domain
PsMapExec SMB -Targets Servers -Domain Security.local

# Enumerates only domain controllers from the domain
PsMapExec SMB -Targets DCs -Domain Security.local

# Enumerates only workstations from the domain
PsMapExec SMB -Targets Workstations -Domain Security.local

# Specifies a particular computer by FQDN
PsMapExec SMB -Targets DC01.Security.local -Domain Security.local

# Uses a wildcard pattern to match hostnames
PsMapExec SMB -Targets SRV0* -Domain Security.local

# Loads a list of targets from a file
PsMapExec SMB -Targets C:\Targets.txt -Domain Security.local

# Specifies a single IP address as a target
PsMapExec SMB -Targets 192.168.56.11 -Domain Security.local

# Specifies a range of IPs using CIDR notation
PsMapExec SMB -Targets 192.168.56.0/24 -Domain Security.local
```