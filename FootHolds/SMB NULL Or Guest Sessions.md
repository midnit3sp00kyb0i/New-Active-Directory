# From Linux
```
smbmap -H [ip/hostname]
rpcclient -U "" -N [ip]
smbclient \\\\[ip]\\[share name]
echo exit | smbclient -L \\\\[ip]
nmap --script smb-enum-shares -p 139,445 [ip]
```


# From Windows
```cmd-session
net use \\DC01\ipc$ "" /u:""
```