# From Linux
Query users group membership with rpcclient and supplying the RID of the user:
```
rpcclient -U "" -N 172.16.5.13

rpcclient $> enumdomgroups <RID>
```
Query memebers of a group with rpcclient:
```
rpcclient -U user%pass -N server01 -c "netlocalgroupgetmembers Administrators"
```
Enumerate domain admins with winldapsearch:
```shell-session
python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 --da
```
# From Windows
## Get Group Info
Get information about domain groups:
```
net group /domain
```
Get group information with Active Directory module:
```
Import-Module ActiveDirectory
Get-ADGroup -Identity "Backup Operators"
```
## Get Members
List domain admins:
```
net group "Domain Admins" /domain
```
Use PowerView to get group members:
```
Get-DomainGroupMember -Identity "Domain Admins" -Recurse
```
Get members of group:
```
net group "<groupname>" /domain
```
Get members with Active Directory module:
```
Import-Module ActiveDirectory
Get-ADGroupMember -Identity "Backup Operators"
```