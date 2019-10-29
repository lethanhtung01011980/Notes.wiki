Exploit and execute attacking command at a specific address
* ASCII: From Hex to character https://en.wikipedia.org/wiki/ASCII => 41 ~ A, 42 ~ B

## Sample SLMail exploit
* URL: https://www.exploit-db.com/exploits/638. 
* 0x783d6ddf is sample return address and sc is sample exploit code: `buffer = '\x41' * 4654 + struct.pack('<L', 0x783d6ddf) + '\x90'*32 + sc `

## Immunity Debugger
* Immunity Debugger (RECOMMENDED): http://www.immunityinc.com/products/debugger/index.html
* d esp => The content of the stack.

## WinDbg
* WinDbg: https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/debugger-download-tools

## Locate EIP address
* Create data with 5000 characters in ASCII: /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l 5000
* Lookup the offset in HEX: /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l 5000 -q 12345678 (Hex address)

![image](https://user-images.githubusercontent.com/55306768/67738257-763beb00-fa40-11e9-986d-4561e4b8d4c9.png)
