## Notes
* SNMP protocols 1, 2, and 2c offer no traffic encryption
* Weak authentication schemes
* Commonly left configured with default public and private community strings

## 1. MIB tree
* http://publib.boulder.ibm.com/infocenter/pseries/v5r3/index.jsp?topic=/com.ibm

## 2. SNMP Scan
### 2.1 Nmap
* `nmap -sU --open -p 161 x.x.x.1-254 -oG mega-snmp.txt`

### 2.2 onesixtyone
* `echo public > community`
* `echo private >> community`
* `echo manager >> community`
* `for ip in $(seq 1 254);do echo x.x.x.$ip;done > ips`
* `onesixtyone -c community -i ips`

## 3. SNMP Enumeration
### 3.1 snmpwalk

### 3.2 snmp-check