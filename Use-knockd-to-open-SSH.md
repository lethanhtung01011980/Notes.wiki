## Goals
* To use knockd to open SSH port in some case
* Ref: https://alamot.github.io/nineveh_writeup/#getting-shell-using-phpliteadmin

## Steps
In Victim:
* Check sequence of ports: `less /etc/knockd.conf`
![image](https://user-images.githubusercontent.com/55306768/84904994-3d897880-b0da-11ea-884d-e702e24e4032.png)

In Attacker:
* apt-get install knockd
* knock 10.10.10.43 571 290 911
* Open victim port: ssh 10.10.10.43