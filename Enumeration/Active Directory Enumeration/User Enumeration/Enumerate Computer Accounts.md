# From Linux
#  From Windows
```
net group "domain computers" /domain
net view
net view /domain
```
dsquery List all computers:
> Must be SYSTEM
```powershell-session
dsquery computer
```
dsquery List domain controllers in current domain:
> Must be SYSTEM
```powershell-session
dsquery * -filter "(userAccountControl:1.2.840.113556.1.4.803:=8192)" -limit 5 -attr sAMAccountName
```