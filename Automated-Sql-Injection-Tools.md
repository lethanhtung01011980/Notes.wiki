## Goals
* Automated check for sql injection vulnerabilities
* Prohibited in exam.

## SQLMAP
Scan target
* sqlmap -u http://10.11.21.27 --crawl=3 --batch --forms --threads=5 -a
* SQL injection points: /root/.sqlmap/output/victim-ip/log
* --batch uses default answer without asking.
* --threads=THREADS

![image](https://user-images.githubusercontent.com/55306768/70881230-75feab80-1ffe-11ea-8889-fbadfc95471b.png)