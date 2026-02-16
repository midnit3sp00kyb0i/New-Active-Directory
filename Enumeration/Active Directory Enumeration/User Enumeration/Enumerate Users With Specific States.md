
# Admin Access
## From Windows
Use PowerView to test admin access with netonly session:
```
Test-AdminAccess -ComputerName ACADEMY-EA-MS01
```

---
# Logged On Users
## From Linux
Enumerate logged on users with nxc:
```
sudo nxc smb 172.16.5.130 -u forend -p Klmcargo2 --loggedon-users
```

---
# Users Who Can RDP To Host
## From Windows
Find who can RDP to a host. Get the members of Remote Desktop Users on a given host:
```powershell-session
Get-NetLocalGroupMember -ComputerName ACADEMY-EA-MS01 -GroupName "Remote Desktop Users"
```

---
# Users Who Can WinRM To Host
## From Windows
Find who can WinRM to a host. Get the members of Remote Management Users on a given host:
```powershell-session
Get-NetLocalGroupMember -ComputerName ACADEMY-EA-MS01 -GroupName "Remote Management Users"
```
Bloodhound cypher:
```cypher
MATCH p1=shortestPath((u1:User)-[r1:MemberOf*1..]->(g1:Group)) MATCH p2=(u1)-[:CanPSRemote*1..]->(c:Computer) RETURN p2
```