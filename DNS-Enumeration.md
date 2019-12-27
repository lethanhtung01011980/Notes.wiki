## Common commands
* host -t ns abc.com
* host -t mx abc.com
* host www.abc.com
* Brute force lookup: for ip in $(cat list.txt);do host $ip.abc.com;done
* Reverse lookup: for ip in $(seq 155 190);do host x.x.x.$ip;done |grep -v "not found"