## Goals
* Change permission of a file in Windows

## Usage
* Only if has Full privilege on folder
* Check permission of a folder: `icacls Desktop`
* Set file permission of a file in subfolder: `icacls root.txt /grant alfred:F`

cacls Windows utility to view/edit file permissions
* `cacls “c:\users\Administrator\Desktop\root.txt” /E /P Alfred:F`
* /E to edit ACL
* /P to set permissions
* Alfred:F to give Alfred full control of the file