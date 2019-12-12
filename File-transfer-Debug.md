## Goals
* For 32-bit Windows
* use non-interactive echo commands to write out the binary file in its hex value equivalents
* Then use debug.exe to assemble the written text file into a binary file
* There is a 64k byte size limit to the files that can be created by debug.exe

## Make the transmitted file smaller
To make nc.exe smaller
* Location: /usr/share/windows-binaries/nc.exe
* upx -9 nc.exe

## Convert transmitted file to TEXT file
* debug.exe is used by exe2bat
* locate exe2bat
* /usr/share/windows-binaries/exe2bat.exe
* wine /usr/share/windows-binaries/exe2bat.exe nc.exe nc.txt
* head nc.txt
![image](https://user-images.githubusercontent.com/55306768/70700623-a2b07b80-1cfd-11ea-9aae-9e15d2bf84b0.png)

## Copy and paste to non-interactive remote shell
* To copy content of the above file in a non-interactive remote shell 
* To execute and download a file

