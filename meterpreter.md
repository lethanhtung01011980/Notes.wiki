## Note
* Not allow in exam

Enable debug in msfconsole
* set VERBOSE true
* set DBGTRACE true

In session,
* getuid => can only run if get admin
* sysinfo => Check if x64 and if meterpreter is x64

Set Payload
* x86 (default): windows/meterpreter/reverse_tcp
* x64: set payload windows/x64/meterpreter/reverse_tcp

Migrate to x64 process
* In meterpreter session, `migrate [id]`
