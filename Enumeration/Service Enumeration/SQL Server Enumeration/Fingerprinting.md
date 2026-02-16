
Further reading:
OSCP XLSX sheet MSSQL attacks linked server.

---
# Fingerprinting
Normal mode:
```shell-session
nmap -Pn -sV -sC -p1433 10.10.10.125
```
Hidden mode:
```shell-session
nmap -Pn -sV -sC -p 2433 10.10.10.125
```
## Authentication
## From Windows
### SQLCMD
```cmd-session
sqlcmd -S SRVMSSQL -U julio -P 'MyPassword!' -y 30 -Y 30
```

> [!NOTE] Note
> **Note:** When we authenticate to MSSQL using `sqlcmd` we can use the parameters `-y` (SQLCMDMAXVARTYPEWIDTH) and `-Y` (SQLCMDMAXFIXEDTYPEWIDTH) for better looking output. Keep in mind it may affect performance.
### PowerUpSQL 
```powershell-session
import-module PowerUpSQL.ps1

Get-SQLQuery -Verbose -Instance "172.16.5.150,1433" -username "inlanefreight\damundsen" -password "SQL1234!" -query 'Select @@version'
```

## From Linux
### SQSH
```shell-session
sqsh -S 10.129.203.7 -U julio -P 'MyPassword!' -h
```
or:
```shell-session
mssqlclient.py -p 1433 julio@10.129.203.7 -windows-auth # force windows auth
mssqlclient.py -p 1433 julio@10.129.203.7 
```

> [!NOTE] 
> If we don't specify a domain or hostname, it will assume SQL Authentication and authenticate against the users created in the SQL Server. Instead, if we define the domain or hostname, it will use Windows Authentication. If we are targetting a local account, we can use `SERVERNAME\\accountname` or `.\\accountname`.


