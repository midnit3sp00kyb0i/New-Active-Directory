
# System Information
Get report of system information:
```
systeminfo
```
Get system information from WMI:
```
wmic computersystem get Name,Domain,Manufacturer,Model,Username,Roles /format:List
```
Get the OS Version:
```
[System.Environment]::OSVersion.Version
```
Get patches and hotfixes
```
wmic qfe get Caption,Description,HotFixID,InstalledOn
```
Get environment variables:
```
set
```

# Domain Information

Get domain and DC information:
```
wmic ntdomain list /format:list
```
Get domain name:
```
echo %USERDOMAIN%
```
Get DC that the host checks in with:
```
echo %logonserver%
```
Get domain and forest information:
```powershell-session
wmic ntdomain get Caption,Description,DnsForestName,DomainName,DomainControllerAddress
```
# Network Information
Get the machines hostname:
```
hostname
```
Get network adapter state and configurations:
```
ipconfig /all
```
Get ARP table:
```
arp -a
```
Get routes
```
route print
```
Get firewall status:
```
netsh advfirewall show allprofiles
```

# User / Activity Enumeration
Get information about your user:
```
net user %username%
```
List all local and domain accounts:
```
wmic useraccount list /format:list
```
List all local groups:
```
wmic group list /format:list
```
Get login sessions:
```
qwinsta
```
Dump information about any system accounts that are being used as service accounts:
```
wmic sysaccount list /format:list
```
# Group Enumeration
Get members of a localgroup:
```
Get-LocalGroupMember -Group "Administrators"
```
Get local groups:
```
net localgroup
```
Get domain groups:
```
net groups
```

# Process / Service Activity
List all processes:
```
wmic process list /format:list
```
Dump information about any system accounts that are being used as service accounts:
```
wmic sysaccount list /format:list
```

# LAPS Enumeration
```powershell-session
Find-LAPSDelegatedGroups
```
The `Find-AdmPwdExtendedRights` checks the rights on each computer with LAPS enabled for any groups with read access and users with "All Extended Rights." Users with "All Extended Rights" can read LAPS passwords and may be less protected than users in delegated groups, so this is worth checking for.
```powershell-session
Find-AdmPwdExtendedRights
```
We can use the `Get-LAPSComputers` function to search for computers that have LAPS enabled when passwords expire, and even the randomized passwords in cleartext if our user has access.

```powershell-session
Get-LAPSComputers
```