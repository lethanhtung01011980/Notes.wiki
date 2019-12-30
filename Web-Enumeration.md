## Goals
* Search for hidden urls
* Look for HTTP codes: 200 (OK), 301 (Moved), 302 (Moved), 403 (Unauthorized)
* https://en.wikipedia.org/wiki/List_of_HTTP_status_codes

## gobuster
* `gobuster dir -w /usr/share/wordlists/dirb/common.txt -u http://victim-ip`