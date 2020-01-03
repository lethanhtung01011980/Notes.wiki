## Goals
* To scan for NFS share

## Enumerate NFS share
* `nmap -sV --script=nfs-ls victim-ip`
* `showmount -e victim-ip`