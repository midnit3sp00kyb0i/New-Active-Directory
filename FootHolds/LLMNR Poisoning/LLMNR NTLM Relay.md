
| Prerequisites                        |
| ------------------------------------ |
| If over SMB, SMB signing must be off |

---
> [!NOTE] Description
> If a victim for whatever reason is unable to resolve another hostname via DNS, it will broadcast a LLMNR / NBT-NS message querying the IP of the hostname it is trying to resolve. It will trust the response, so an attacker can respond with an IP that they control. If the victim is attempting to resolve the IP of a service which it is going to authenticate to such as SMB, the attacker supplies a controlled IP (often the IP of the interface that is on the same network as the victim on the attack box), with rouge services such as an SMB server which dumps NTLM responses. If the victim tries to authenticate, the attacker can relay this authentication to another service and gain a session as the victim user.
