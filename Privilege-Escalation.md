# Goal:
* To get admin / root privilege

## Get more info after getting low-privilege shell
### Windows
* Get OS: systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
* Get hostname: hostname
* Get username (Not working?): echo %username%
* Get all users: net users
* Get a user: net user [username]

### Linux