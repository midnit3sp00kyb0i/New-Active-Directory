# From Windows
## PowerView Automated
Convert the username to a SID:
```
Import-Module .\PowerView.ps1
$sid = Convert-NameToSid wley
```
find all domain objects that our user has rights over by mapping the user's SID using the `$sid` variable to the `SecurityIdentifier` property. The `ResolveGUIDs` flag resolves access rights from returned GUIDs automatically. This may take a while to run:
```powershell-session
Get-DomainObjectACL -ResolveGUIDs -Identity * | ? {$_.SecurityIdentifier -eq $sid} 
```

## Powerview Map GUIDs Manually
Import the module:
```
Import-Module .\PowerView.ps1
```

The user that your finding the DACLs of, get their SID:
```powershell-session
 $sid = Convert-NameToSid wley
```
Get the GUIDs associated with the rights the user has over other objects:
```powershell-session
Get-DomainObjectACL -Identity * | ? {$_.SecurityIdentifier -eq $sid}
```
Extract ObjectAceType and store it in variable `$guid`:
```powershell-session
$guid= "00299570-246d-11d0-a768-00aa006e0529"
```
Then run the following to map the GUID to the name of the right:
```
Get-ADObject -SearchBase "CN=Extended-Rights,$((Get-ADRootDSE).ConfigurationNamingContext)" -Filter {ObjectClass -like 'ControlAccessRight'} -Properties * |Select Name,DisplayName,DistinguishedName,rightsGuid| ?{$_.rightsGuid -eq $guid} | fl
```

# From Linux
