# Basic Domain Info
## From Linux
Domain info with rpcclient:
```shell-session
rpcclient -U "" -N 172.16.5.5

rpccllient $> querydominfo
```
## From Windows
Get domain information with Active Directory module:
```
Import-Module ActiveDirectory
Get-ADDomain
```

---
# Domain Password Policy
## From Linux
Get password policy with nxc null bind or authenticated:
```
nxc smb 192.168.1.0/24 -u '' -p '' --pass-pol
```
Get password policy with rpcclient null bind or authenticated:
```
rpcclient -U "" -N 172.16.5.5

getdompwinfo
```
Get password policy with enum4linux:
```
enum4linux-ng -P <DC ip> -oA enum4linux-ng.out

enum4linux -U 172.16.5.5  | grep "user:" | cut -f2 -d"[" | cut -f1 -d"]"
```
Get password policy Using ldapsearch:
```shell-session
ldapsearch -h <DC IP> -x -b "DC=INLANEFREIGHT,DC=LOCAL" -s sub "*" | grep -m 1 -B 10 pwdHistoryLength
```
## From Windows
Using PowerView:
```powershell-session
import-module .\PowerView.ps1
Get-DomainPasswordPolicy
```
---
# Domain Trusts
## From Linux
## From Windows
Get domain trusts with Active Directory module:
```
Import-Module ActiveDirectory
Get-ADTrust -Filter *
```
Get domain trusts with PowerVIew:
```
Get-DomainTrustMapping
```
