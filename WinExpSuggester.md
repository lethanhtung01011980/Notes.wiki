## Goals
* Already has systeminfo
* To scan for local windows exploit

## Sample
* `git clone https://github.com/AonCyberLabs/Windows-Exploit-Suggester`
* `cd /Windows-Exploit-Suggester`
* `./windows-exploit-suggester.py --update`
* `./windows-exploit-suggester.py --database 2020-04-12-mssb.xls --systeminfo ../10.10.10.5.systeminfo`
