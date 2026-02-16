# From Linux
# From Windows
Get groups of group with PowerView:
```powershell-session
Get-DomainGroup -Identity "Help Desk Level 1" | select memberof
```


