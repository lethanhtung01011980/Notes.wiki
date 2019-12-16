## Goals
* Automated check for sql injection vulnerabilities
* Prohibited in exam.

## SQLMAP
Scan target with depth 1
* sqlmap -u http://victim-ip --crawl=1 ----batch
* Output directory: /root/.sqlmap/output/
* --batch uses default answer without asking.
* --threads=THREADS