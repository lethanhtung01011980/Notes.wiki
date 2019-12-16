## Goals
* Automated check for sql injection vulnerabilities
* Prohibited in exam.

## SQLMAP
Scan target with depth 1
* sqlmap -u http://victim-ip --crawl=1 ----batch
* SQL injection points: /root/.sqlmap/output/victim-ip/log
* --batch uses default answer without asking.
* --threads=THREADS

![image](https://user-images.githubusercontent.com/55306768/70881230-75feab80-1ffe-11ea-8889-fbadfc95471b.png)