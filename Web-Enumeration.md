## Goals
* Search for hidden urls
* Look for HTTP codes: 200,204,301,302,307,401,403
* https://en.wikipedia.org/wiki/List_of_HTTP_status_codes
* https://blog.bssi.fr/evaluation-des-performances-doutils-de-bruteforce-url/

## nmap
* `nmap -sV --script=http-enum -p80 -n victim-ip`

## gobuster
* To search for hidden urls
* Can enumerate on DNS subdomains
* `gobuster dir -w /usr/share/wordlists/dirb/common.txt -o victim-output.txt -u http://victim-ip`
* -t num-threads

## nikto
* To check the security of HTTP headers
* `nikto -host http://victim-ip`

##
* `dirb http://victim-ip /usr/share/wordlists/dirb/common.txt`
* Single thread
* -c cookie