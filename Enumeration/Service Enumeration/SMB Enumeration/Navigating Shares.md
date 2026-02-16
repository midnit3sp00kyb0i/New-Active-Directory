# From Linux
List shares with smbclient:
```
echo exit | smbclient -L \\\\[ip]
```
List shares with nmap:
```
nmap --script smb-enum-shares -p 139,445 [ip]
```
List shares using smbmap:
```shell-session
smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5
```
Enumerate share contents with smbmap:
```
smbmap -H 10.129.14.128 -r <sharename>
```
Enumerate share directories recursively with smbmap:
```shell-session
smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5 -R 'Department Shares' --dir-only
```
Recursive share file listing with smbmap:
```shell-session
smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5 -R 'Department Shares'
```
Identify readable files in shares with nxc. Digs through each readable share and gives all readable files:
```shell-session
sudo nxc smb 172.16.5.5 -u forend -p Klmcargo2 -M spider_plus --share 'Department Shares'
```
Upload files with smbmap:
```shell-session
smbmap -H 10.129.14.128 --upload test.txt "notes\test.txt"
```
Download files with smbmap:
```shell-session
smbmap -H 10.129.14.128 --download "notes\note.txt"
```
Download everything from a share:
```
smbclient "\\\\10.10.10.100\\Replication"  
recurse on  
prompt off  
mget *
```
# From Windows
List all shares on a domain:
```
net view /all /domain[:domainname]
```
List all shares on a computer:
```
net view \computer /ALL
```
Use a share:
```
net use x: \computer\share
```
