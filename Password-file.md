## Goals
* Already had shell
* To get passwords and password hashes


## Generate password files
Sample password files
* /usr/share/wordlists/

Generate password file
* crunch min-chars max-chars allow-charset -o output.txt. `crunch 6 6 0123456789ABCDEF -o crunch1.txt`
* Pre-defined character-set: `crunch 4 4 -f /usr/share/crunch/charset.lst mixalpha -o crunch1.txt`

Special charater placeholders
* `crunch 8 8 -t ,@@^^%%%`: [Capital Letter] [2 x lower case letters] [2 x special chars] [3 x numeric]
![image](https://user-images.githubusercontent.com/55306768/71057583-c0636200-218f-11ea-810e-48b1d40ee6f7.png)

## Get Windows password hash - FgDump
In-memory attack to get password hash
* Pwdump: `/usr/share/windows-binaries/fgdump/PwDump.exe`
* fgdump: Pwdump + Kill local antivirus. `/usr/share/windows-binaries/fgdump/fgdump.exe`

Use "type" to view the file
* type 127.0.0.1.pwdump

## Get Windows Cleartext password - WCE
To obtain clear text password and hashes from DLL files or memory
* /usr/share/wce/wce32.exe
* /usr/share/wce/wce64.exe
* /usr/share/wce/wce-universial.exe
* To dump cleartext passwords: `wce-universial.exe -w`

## Password profiling
To get common words from website
* Min words 6:  `cewl xyz.com -m 6 -w output.txt`

