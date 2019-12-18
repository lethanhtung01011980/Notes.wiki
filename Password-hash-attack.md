## Goals
* To crack obtained password hash

## Identify hash type
* In Kali, `hash-identifier`
* Then key in hash

## Windows - Crack the hash dump
* pwdump from Windows: `john 127.0.0.1.pwdump`
* Use with wordlist: `john --wordlist=/usr/share/wordlists/rockyou.txt 127.0.0.1.pwdump`
* Use with wordlist + mutation: `john --rules --wordlist=/usr/share/wordlists/rockyou.txt
127.0.0.1.pwdump`

