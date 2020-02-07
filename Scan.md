# Goal
* Search for open ports and public services
* **More on Nmap scan**: https://github.com/lethanhtung01011980/Notes/wiki/Port-Scanning
* **Zenmap-Nmap GUI**: zenmap

## Quick scan ALL ports!!!
* **`nmap -p- -T4 -A -v victim-ip`** <======= MUST DO THIS FIRST
* zenmap => Intensive scan, all TCP ports <======= OR MUST DO THIS FIRST

## Target a port !!!
* `nmap -sC -sV -p$ports victim-ip` <========== TARGET A PORT

## Scan for OS
* Seldom have good result: nmap -O -Pn victim_ip
* Check output of SMB vulnerabilities
* Windows 5.0 = Windows 2000
* Windows 5.1 = Windows XP

## Scan for webmin
* nmap -p 10000 10.11.1.1-254 -oG webmin-sweep.txt
* grep open webmin-sweep.txt | cut -d" " -f2

## To scan for FTP with backdoor
* ftp-proftpd-backdoor.nse
* ftp-vsftpd-backdoor.nse
* ftp-vuln-cve2010-4221.nse

## Scan for anonymous FTP
* nmap -v -p 21 --script=ftp-anon.nse 10.11.1.1-254 -oG anon-ftp-sweep.txt
* grep open anon-ftp-sweep.txt | cut -d" " -f2
* ftp $ip ==> Username: anonymous ==> Password: blank
* FTP command line: https://tecadmin.net/download-upload-files-using-ftp-command-line/ and https://www.cs.colostate.edu/helpdocs/ftp.html
* ftp -p $ip   => Passive mode
* ftp> ls
* ftp> cd uploads
* ftp> put index.html
* ftp> delete index.html
* ftp> get index.html

## Scan for SMB
* nmap -v $ip --script smb-os-discovery.nse

## Check SMTP name and version
* nc victim_ip 25

## Command line in Windows
* Read a text file: more "C:\Program Files\freeSSHd\FreeSSHDService.ini"
