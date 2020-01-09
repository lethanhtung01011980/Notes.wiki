## Goals
* To send file via nc

## Listen and receive
* Receive a file using netcat: `nc -nlvp 5678 > incoming.exe`

## Send
* Send a file using netcat: `nc -nv $ip 5678 < /usr/share/windows-binaries/wget.exe`
