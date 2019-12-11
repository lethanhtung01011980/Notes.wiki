## Goals
* To use legitimate administrative tools
* To upload reverse shell code to victim 

## Linux victims
* To use pre-installed netcat, curl or wget

## Windows victims
### Uploading Files With TFTP
* Pre-installed: Up to WinXP, 2003 
* Need to install: Win7 and 2008 and above

To install TFTP server in Kali
* mkdir /tftp
* atftpd --daemon --port 69 /tftp
* cp /usr/share/windows-binaries/nc.exe /tftp/