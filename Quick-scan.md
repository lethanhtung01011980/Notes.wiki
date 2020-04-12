## Goals
* To quick start an attack

## Scan
* Scan all: `./nmapAutomator.sh All ip`
* Scan all ports: `nmap -p- -T4 -A -v ip`
* Scan vuln for a port: `nmap -v --script=vuln ip -pXX  -T4`
* Scan exploit for a port:  `nmap -v --script exploit -pXX ip`
* Scan for anonymous FPT: `nmap -v -p 21 --script=ftp-anon.nse ip`