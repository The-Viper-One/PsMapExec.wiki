#### General
```
 +---------------------+--------------+-----------------------------------------------------------------+
 | Parameter           |    Value     | Description                                                     |
 +---------------------+--------------+-----------------------------------------------------------------+
 | -Command            |    whoami    | Executes a command on the target system                         |
 | -CurrentUser        |     N/A      | Defaults to current user context without other credentials      |
 | -Domain             |    Domain    | Sets the domain for the operation, defaults to user's domain    |
 | -DomainController   |      DC      | Identifies which Domain controller to authenticate against      |
 | -Force              |     N/A      | Forces execution with domain admin credentials                  |
 | -Flush              |     N/A      | Clears LDAP variables for long-term, large environments         |
 | -Module             |    Module    | Specifies the module for command execution                      |
 | -NoBanner           |     N/A      | Hides the script banner                                         |
 | -NoParse            |     N/A      | Avoids parsing some module outputs                              |
 | -Rainbow            |     N/A      | Uses online rainbow tables for specific module hash analysis    |
 | -SuccessOnly        |     N/A      | Shows only successful results                                   |
 | -Timeout            |     int      | Sets the port scan timeout in milliseconds                      |
 | -Threads            |     int      | Determines thread count, default is 30                          |
 +---------------------+--------------+-----------------------------------------------------------------+
```
 
#### Methods 
```
+---------------------+--------------------------------------------------------------------------+
| Method              | Description                                                              |
+---------------------+--------------------------------------------------------------------------+
| DCSync              | DCSync all users or a single user against a specified DC                 |
| Inject              | Inject a Base64 encoded Kerberos ticket                                  |
| Kerberoasting       | Performs Kerberoasting                                                   |
| LDAP                | Perform abuse over LDAP                                                  |
| LDAPS               | Perform abuse over LDAPS                                                 |
| RDP                 | Check RDP access with specified username and password                    |
| SMB                 | Check access or execute commands and modules over SMB                    |
| Spray               | Spray hashes or passwords against all users or specified groups          |
| WinRM               | Check access or execute commands and modules over WinRM                  |
| WMI                 | Check access or execute commands and modules over WMI                    |
+---------------------+--------------------------------------------------------------------------+


```

#### Authentication
```
 +---------------------+--------------+-----------------------------------------------------------------+
 | Parameter           |    Value     | Description                                                     |
 +---------------------+--------------+-----------------------------------------------------------------+
 | -Hash               | RC4 or AES   | Hash value. Must be supplied with -Username                     |
 | -LocalAuth          |     N/A      | Specifies local account authentication                          |
 | -Password           |   Password   | Password value. Must be supplied with -Username                 |
 | -Ticket             |    Ticket    | B64 encoded Kerberos ticket for authentication.                 |
 +---------------------+--------------+-----------------------------------------------------------------+
```

#### Command Execution
```
 +---------------------+--------------+-----------------------------------------------------------------+
 | Parameter           |    Value     | Description                                                     |
 +---------------------+--------------+-----------------------------------------------------------------+
 | -Command            |   Command    | Runs the specified command on the remote system                 |
 | -Module             |   Module     | Specifies the module for command execution                      |
 | -ShowOutput         |     N/A      | Displays output for executed modules. Commands shown by default |
 +---------------------+--------------+-----------------------------------------------------------------+
```
 
#### Spraying

```
 +---------------------+--------------+-----------------------------------------------------------------+
 | Parameter           |    Value     | Description                                                     |
 +---------------------+--------------+-----------------------------------------------------------------+
 | -AccountAsPassword  |      N/A     | Sprays SAM Account names as passwords                           |
 | -EmptyPassword      |      N/A     | Sprays blank passwords                                          |
 | -SprayHash          | RC4/AES/NTLM | defines the hash value for spraying                             |
 | -SprayPassword      |   Password   | defines the password value for spraying                         |
 +---------------------+--------------+-----------------------------------------------------------------+
```