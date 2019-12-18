Sample password files
* /usr/share/wordlists/

Generate password file
* crunch min-chars max-chars allow-charset -o output.txt. `crunch 6 6 0123456789ABCDEF -o crunch1.txt`
* Pre-defined character-set: `crunch 4 4 -f /usr/share/crunch/charset.lst mixalpha -o crunch1.txt`