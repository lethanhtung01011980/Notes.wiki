## Goals
* Bi-directional communications

## Local port forwarding
Access to <local PC port>, then being forward to <tunnel-gateway-port> of <<tunnel-gateway>. Then to <remote target port> of <remote target>
* In restricted PC: `ssh <tunnel-gateway> -p <tunnel-gateway-port> -L <local PC port>:<remote target host>:<remote target port>`
* Then access `localhost` with port `<local PC port>`