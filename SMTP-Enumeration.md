## Goals
* To check for existing users on a mail server

## Common commands
* Ref: https://tools.kali.org/information-gathering/smtp-user-enum
* `smtp-user-enum -M VRFY -U /usr/share/wordlists/dirb/common.txt -t 192.168.2.4`
* VRFY: to ask the server to verify an email address
* EXPN: to ask the server for the membership of a mailing list
* Read email: **cat /var/mail/amrois**