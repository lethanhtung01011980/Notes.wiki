## RDP
Ref: 
* https://pureinfotech.com/enable-remote-desktop-command-prompt-windows-10/

Windows 2003+
* Enable Remote Desktop: `reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f`

## SSH