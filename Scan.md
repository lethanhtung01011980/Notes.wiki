# Scan
## Scan for webmin
* nmap -p 10000 10.11.1.1-254 -oG webmin-sweep.txt
* grep open webmin-sweep.txt | cut -d" " -f2
