##Assumption
* Don't have root/SYSTEM privilege yet.
* Already have hash of password via LFI or RFI

## Cracking password hash
* Have the content of /etc/passwd and /etc/shadow in password.txt and shadow.txt
* Should be MD5 ($1 in /etc/shadow)
* unshadow 141-password.txt 141-shadow.txt > 141-unshadow.txt
* john --rules --wordlist=/usr/share/wordlists/rockyou.txt 141-unshadow.txt
![image](https://user-images.githubusercontent.com/55306768/67465140-d01e6880-f66e-11e9-94fa-7166dcf10060.png)

* 25 nodes: john --rules --fork=25 --wordlist=/usr/share/wordlists/rockyou.txt 141-unshadow.txt