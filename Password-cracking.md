##Assumption
* Don't have root/SYSTEM privilege yet.
* Already have hash of password via LFI or RFI

## Cracking password hash
* Have the content of /etc/passwd and /etc/shadow
* Should be MD5
* unshadow 141-password.txt 141-shadow.txt > 141-unshadow.txt
* john --rules --wordlist=/usr/share/wordlists/rockyou.txt 141-unshadow.txt