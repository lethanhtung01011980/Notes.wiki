After added admin users

## Windows
* rdesktop -u newuser -p newpass victim_ip <=========== May need to run this to open a dummy RDP if LoginError timeout

Search for a file
* `C:\>dir /s /b proof.txt`
* `C:\>dir /s /b network-secret.txt`

Read a file
* `C:\>type "C:\Documents and Settings\Administrator\Desktop\proof.txt"`
* `C:\>type "C:\Documents and Settings\Administrator\Desktop\network-secret.txt"`

## Linux
* ssh -u root -p
* find / -name proof.txt