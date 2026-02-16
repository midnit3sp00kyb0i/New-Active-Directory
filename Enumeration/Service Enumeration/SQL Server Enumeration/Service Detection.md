
# From Windows
Detect SQL Server instances with PowerUpSQL:
```
Import-Module .\PowerUpSQL.ps1
Get-SQLInstanceDomain
```
Detect SQL Server instances with nxc:
```
nxc.exe mssql ./ips.txt -u '' -p '' -d ''
```

# From Linux
Detect SQL Server instances with nxc:
```
nxc mssql ./ips.txt -u '' -p ''
```
