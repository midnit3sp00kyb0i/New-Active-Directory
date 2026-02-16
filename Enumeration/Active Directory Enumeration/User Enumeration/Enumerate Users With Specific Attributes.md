
# Users With Specific Attributes
Use dsquery to search for users with specific attributes:
> Must be SYSTEM
```powershell-session
dsquery * -filter "(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=32))" -attr <attr> <attr>
```

---
# Users With PASSWD-NOTREQD
Use dsquery to search for users with PASSWD-NOTREQD:
> Must be SYSTEM
```powershell-session
dsquery * -filter "(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=32))" -attr distinguishedName userAccountControl
```

---
# Users Who's Passwords Don't Expire
## From Linux
Enumerate users who's passwords don't expire (often service accounts)
```shell-session
python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 -PU
```
## From Windows
---
# 