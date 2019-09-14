# Scan
## Scan for webmin
* nmap -p 10000 10.11.1.1-254 -oG webmin-sweep.txt
* grep open webmin-sweep.txt | cut -d" " -f2

## Scan for anonymous FTP
* nmap -v -p 21 --script=ftp-anon.nse 10.11.1.1-254 -oG anon-ftp-sweep.txt
