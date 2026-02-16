
| Prerequisites                |
| ---------------------------- |
| A kerberos ticket for a user |

> [!NOTE] Pro Tips
> ### The Double Hop Problem
>  When using WinRM over kerberos, you wont be able to authenticate to stuff! This is because when you use kerberos to get to WinRM, it caches your TGS instead of NT hash, and your TGS cant be used to authenticate to other stuff!  Basically as the TGS is sent and not the TGT you cant access any other services. The TGT is sent also only when unconstrianed delegation is enabled on the server.
>  #### Bypasses For This
>  You can try either `runas /netonly /user:x123 'cmd.exe -c "net view` from within the WinRM session to execute commands over network as other users and provide plaintext password, or create a PSCredential object, and then run `Invoke-Command` and provide creds, or we can import PowerView and use the credential object.  Or if we are using `Enter-PSSession`, we can run `Register-PSSessionConfiguration -Name backupadmsess -RunAsCredential inlanefreight\backupadm` within that session, and then restart the remote WinRM service by runing `Restart-Service WinRM` in that PSRemote session. This will cause our local machine to impersonate our remote machine in context of the user we specified (backupadm) and just talk directly to the domain controller. Register PS Session work around requires the local, and remote machines to both be able to hit the DC.

>  If you already have it installed just change the config file to the new domain info!

---


# Installing
To use [evil-winrm](https://github.com/Hackplayers/evil-winrm) with Kerberos, we need to install the Kerberos package used for network authentication. For some Linux like Debian-based (Parrot, Kali, etc.), it is called `krb5-user`. While installing, we'll get a prompt for the Kerberos realm. Set the domain name and KDC to the host that has the KDC running on it.
```shell-session
sudo apt-get install krb5-user -y
```
# Changing The Config
```shell-session
vim /etc/krb5.conf
```

# Running
```shell-session
evil-winrm -i dc01 -r inlanefreight.htb
```

