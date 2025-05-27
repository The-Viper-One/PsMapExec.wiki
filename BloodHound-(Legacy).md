# PsMapExec & BloodHound (Legacy) Integration

## Overview

PsMapExec streamlines the generation of custom cipher queries tailored for seamless integration into the BloodHound GUI. These queries are automatically compiled into a single file located at:

```
$PWD\PME\BloodHound\Query.txt
```

![Query File Example](https://github.com/user-attachments/assets/b19d93e1-098e-4ad7-a26a-ecf61b56c1ce)

## Functionality

As PsMapExec is used, the query file grows incrementally, incorporating insights gathered during operations. It automatically includes:

- Compromised (Owned) Users
- Compromised (Owned) Computers
- Extracted Credential Types (RC4, AES256, Cleartext Passwords)
- `AdminTo` relationships
- `CanRDP` access paths

## Dynamic Updates Through Activity

The query file updates dynamically based on the method or module invoked within PsMapExec:

- `Spray:`
  - Marks targeted users as owned
  - Updates user nodes with discovered credentials

- `RDP:`
  - Constructs a `CanRDP` path between user and target system

- `WMI/WinRM/SMB:`
  - Marks the target system as owned
  - Creates an `AdminTo` relationship from user to host

- `eKeys/LogonPasswords:`
  - Dumps credentials from memory
  - Marks both the host and any discovered users as owned
  - Updates node properties with retrieved credentials

### Example: Credential Dump

If you successfully extract credentials using memory dumping modules, such as `eKeys` or `LogonPasswords`, for a user like `Yap-Yap`, the updated query file reflects:

- `Yap-Yap` marked as owned
- Node properties enhanced with credential details

![Credential Update](https://github.com/user-attachments/assets/d774d678-a352-4362-bff2-744e18355364)

### Example: Admin Access Discovery

By leveraging discovered credentials for `Yap-Yap`, an `AdminTo` path is revealed showing `Yap-Yap` has administrative access to `MDTSRV@Security.local`. The query file is updated to:

- Mark `MDTSRV` as owned
- Create an `AdminTo` edge from `Yap-Yap` to `MDTSRV`

![AdminTo Relationship](https://github.com/user-attachments/assets/7d3d6dcb-a4b4-4b76-a2c3-3516cf57b503)

### Example: RDP Access

Using `Yap-Yap`'s credentials to probe RDP access results in `CanRDP` relationships being visualized, such as access to `SRV2012`. Since RDP access does not imply full administrative control, `SRV2012` is not flagged as owned.

![CanRDP Path](https://github.com/user-attachments/assets/f34e3b60-fba1-4bd8-a79f-702388fffd56)
