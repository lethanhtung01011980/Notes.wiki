## Goals
* Bi-directional communications

## Local port forwarding
Similar to the port forwarding effects
* In restricted PC: `ssh <tunnel-gateway> -p <tunnel-gateway-port> -L <local PC port>:<remote target host>:<remote target port>`
* Then access `localhost` with port `<local PC port>`