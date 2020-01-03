## Goals
* To exploit BO

## What to look for
* Source code with array[xx]

## To compile without stack protection
* gcc -o jail jail.c -m32 -z execstack
* service jail stop
* cp jail /usr/local/bin/jail
* service jail start
