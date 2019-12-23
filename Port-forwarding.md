## Goals
* Accepting traffic on a given IP address and port and then simply redirecting it to a different IP address and port

## Port forwarding tool 
rinetd
* apt-get install rinetd
* cat /etc/rinetd.conf
* bindadress bindport connectaddress connectport
* dummy-trusted-ip trusted-port real-server-ip real-server-port
* Any bindaddress = 0.0.0.0
* systemctl restart rinetd