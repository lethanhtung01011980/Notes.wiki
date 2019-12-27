## Notes
* SNMP protocols 1, 2, and 2c offer no traffic encryption
* Weak authentication schemes
* Commonly left configured with default public and private community strings

## MIB tree
* http://publib.boulder.ibm.com/infocenter/pseries/v5r3/index.jsp?topic=/com.ibm

## SNMP Scan
* `nmap -sU --open -p 161 x.x.x.1-254 -oG mega-snmp.txt`