On windows to enable anonymous access on a native Windows share:
```
reg add HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters /v AllowInsecureGuestAuth /t reg_dword /d 00000001 /f

Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force
```


# Best Way
Disable LanManServer in services.msc. It is called Server.
```
services.msc
```
To portforward from 445 to 4455:
```
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=445 connectaddress=127.0.0.1 connectport=4455

```
To remove the portforward:
```
netsh interface portproxy delete v4tov4 listenaddress=0.0.0.0 listenport=445
```

```
netsh interface portproxy delete v4tov4 listenport=PORT listenaddress=LISTEN_IP
```
Check all portforwarding rules:
```
netsh interface portproxy show all
```
Restart machine.
Run smbserver.py:
```
smbserver.py -port 4455 shareboi C:\Temp\share -smb2support -debug
```

