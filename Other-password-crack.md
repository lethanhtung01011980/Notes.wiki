## Goals
* To crack password of zip and rar files

## To convert binary to base64 for simple copy
* `base64 keys.rar`

## Crack zip
* cd /usr/share/wordlists
* gunzip rockyou.txt.gz
* fcrackzip -u -D -p '/usr/share/wordlists/rockyou.txt' bank-account.zip
* unzip bank-account.zip

## Crack rar
* `rar2john keys.rar > keys.hash`
* `john keys.hash --wordlist=wordlist.txt`

## Crack weak public key
* https://github.com/lethanhtung01011980/RsaCtfTool
* `RsaCtfTool.py --publickey ./rootauthorizedsshkey.pub --private > root.key`
* `ssh root@victim-ip -i root.key`
## Cryptogram solver
* To solve simple crypttogram: https://quipqiup.com/