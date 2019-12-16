## Goals
* Automated check for sql injection vulnerabilities
* Prohibited in exam.

## SQLMAP
Scan target with depth 1
* sqlmap -u http://victim-ip --crawl=1 ----batch
* --batch uses default answer without asking.
* --threads=THREADS