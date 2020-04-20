## Goals
* Runas "admin" with saved admin password
* Already had normal user
* No SYSTEM yet

## Sample usages
* Ref: https://snowscan.io/htb-writeup-access/#
* List saved vaults: `vaultcmd /list`
* List saved creds in saved vaults: `vaultcmd /listcreds:"Windows Vault"` => Check if having Administrator in saved creds
* Not tested: `cmdkey /list`

Runas
* Run as admin: `runas /user:administrator /savecred c:\Users\security\shell.bat`