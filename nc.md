## Common commands
* Listen: `nc -nlvp 4444`
* Connect: `nc -nv victim-ip 4444`
* Listen to receive files: `nc -nlvp 4444 > wget.exe`
* Connect to send file: `nc -nv victim-ip 4444 < wget.exe`