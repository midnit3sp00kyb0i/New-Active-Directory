# From Linux
Using nxc. This will show membercount:
```shell-session
sudo nxc smb 172.16.5.5 -u forend -p Klmcargo2 --groups
```
All groups with rpcclient:
```
rpcclient -U "" -N  172.16.5.13

rpcclient $> enumdomgroups
```
# From Windows
Get domain groups:
```
net groups /domain
```
Use the built-in Active Directory module to get domain groups:
```
Import-Module ActiveDirectory
Get-ADGroup -Filter * | select name
```