Exam guide
* https://support.offensive-security.com/oscp-exam-guide/

We restrict the use of Metasploit on some of the exam challenges, and require documentation of your attack. You will be sent exam instructions with details on which challenges permit metasploit use.
* Using Metasploit to generate shellcode, or using the msf handler is NOT considered "using Metasploit".
* You can use any payload you wish on any of the exam machines, including meterpreter.
* You may only use 'getsystem' or similar privilege escalation commands inside meterpreter on machines which do not explicitly forbid Metasploit usage.

Restriction clarification
* Multi-handler is totally free for use on as many machines as you fancy. Meterpreter payload is not. 
* All modules under exploit (EXCEPT multi-handler), post and auxiliary go under the same restriction as the meterpreter payload.

Btw, if you use staged payload and multi-handler, don't forget to specify the needed shell payload or it may give you meterpreter by default.

Am I allowed to use Nessus or similar scanners in the Exam ?
* Nessus, NeXpose, OpenVAS, or any other mass vulnerability scanners may NOT be used in the OSCP exam. This includes commercial exploit packs such as Metasploit Pro, Canvas, and Core Impact. We also prohibit the use of sqlmap, sqlninja, or any other similar tools.
* Single-target scanners such as DirBuster, Nikto or Metasploit's auxiliary modules are permitted to be used in the exam.

Exam experience:
* https://medium.com/@keplar20/my-experience-of-oscp-proctored-exam-8ce72f7159f9