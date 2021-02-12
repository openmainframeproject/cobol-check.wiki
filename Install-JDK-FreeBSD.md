[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> [[Install Java JDK (Unix and Linux)]] -> 

This document was last updated on February 12, 2021.

There are two options for a JDK: OpenJDK and Oracle JDK. 

## OpenJDK install  

#### Install binaries via pkg 

```shell 
pkg install openjdk15 
``` 

#### Build from source from ports collection 

```shell
cd /usr/ports/java/openjdk15 
make clean install 
```

###
#### Configure

Mount fdesc and proc: 

```shell 
mount -t fdescfs fdesc /dev/fd 
mount -t procfs proc /proc 
``` 

To mount these automatically on startup, add the following entries to /etc/fstab: 

```shell 
fdesc    /dev/fd    fdescfs    rw    0    0 
proc     /proc      procfs     rw    0    0 
``` 

Set the JAVA_HOME variable in ~/.profile: 

```
export JAVA_HOME=/usr/local 
``` 

## Oracle JDK install 

Visit the [Oracle JDK downloads page](https://www.oracle.com/java/technologies/javase-downloads.html) and choose the appropriate version. Follow the instructions documented there. 


