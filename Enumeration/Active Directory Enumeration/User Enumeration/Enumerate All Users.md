# From Linux
Use rpcclient with a null bind or authenticated: and get RIDs:
```
rpcclient -U'%' 10.10.110.17

enumdomusers
```
Get the RID of all users with rpcclient:
```
queryuser <username>
```
Use nxc with null bind or authenticated:
```
sudo nxc smb 172.16.5.5 -u forend -p Klmcargo2 --users
```
Using ldapsearch unauthenticated:
```shell-session
ldapsearch -h 172.16.5.5 -x -b "DC=INLANEFREIGHT,DC=LOCAL" -s sub "(&(objectclass=user))"  | grep sAMAccountName: | cut -f2 -d" "
```
Using enum4linux:
```
enum4linux -a 127.16.5.5
enum4linux -a -u 'user' -p 'pass' 127.16.5.5
```

# From Windows
List domain users:
```
net user /domain
```
Get all domain users with Active Directory module:
```
Get-ADUser -Filter * | Select-Object -ExpandProperty SamAccountName > ad_users.txt

Get-ADUser
```
Use dsquery:
> Must be SYSTEM
```powershell-session
dsquery user
```