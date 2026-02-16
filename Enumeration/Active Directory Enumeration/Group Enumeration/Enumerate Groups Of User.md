
# From Linux
Get groups of user with users RID with rpcclient:
```
rpcclient -U "" -N 172.16.5.13

rpcclient $> enumdomgroups <RID>
```
Find groups of a user with ldapsearch:
```
ldapsearch -x -H ldap://your_server:389 -D "bind_dn" -w "password" \
-b "dc=example,dc=com" "(uid=username)" memberOf
```

# From Windows
Enumerate groups of a user with PowerView:
```
Get-DomainGroup -Identity "wley" | select memberof
```
