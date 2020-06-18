## Goals
* To attack PHPInfo

## LFI + PHPINFO = SHELL
PHPINFO (with upload function) to upload and LFI to get back result.
* Ref: https://forum.hackthebox.eu/discussion/300/nineveh-write-up-by-alamot
![image](https://user-images.githubusercontent.com/55306768/84974483-980fec80-b14d-11ea-8dab-ad77c79d57cb.png)

It's time for some simple maths:
* We have a LFI (http://nineveh.htb/department/manage.php?notes=)
* We have phpinfo() (http://nineveh.htb/info.php)

LFI + phpinfo() = SHELL :D
* Read this: https://www.insomniasec.com/downloads/publications/LFI With PHPInfo Assistance.pdf
* So, we can get our shell using a script like that:
https://www.insomniasec.com/downloads/publications/phpinfolfi.py
* I have modified it a little to make it work for our case:
https://github.com/Alamot/code-snippets/blob/master/hacking/HTB/Nineveh/lfiphpinfo.py

Don't forget to change LHOST, LPORT inside the script and to setup your listener:
* $ nc -lvp 60001
* Usage : python2 ./lfiphpinfo.py 10.10.10.43 80 number_of_threads
* Because we deal with a racing condition, you may have to run this script a couple of times until it succeeds. But I have tested it and it definitely works. :D