
## Tools
* Immunity Debugger (RECOMMENDED): http://www.immunityinc.com/products/debugger/index.html
* WinDbg: https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/debugger-download-tools
* ASCII: From Hex to character https://en.wikipedia.org/wiki/ASCII => 41 ~ A, 42 ~ B

## Immunity Debugger
* d esp => The content of the stack.

## Locate EIP address
* Create data with 5000 characters in ASCII: /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l 5000
* Lookup the offset in HEX: /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l 5000 -q 12345678 (Hex address)