# From Linux
Get the RID of a user with rpcclient:
```
queryuser <username>
```
Get information about user with their RID:
```
rpcclient -U "" -N 172.16.5.13

rpcclient $> query user 0x457
```
# From Windows
Use PowerView to get user information:
```powershell-session
runas /netonly /user:john /p:pass123! cmd.exe

Get-DomainUser -Identity mmorgan -Domain inlanefreight.local | Select-Object -Property name,samaccountname,description,memberof,whencreated,pwdlastset,lastlogontimestamp,accountexpires,admincount,userprincipalname,serviceprincipalname,useraccountcontrol
```
