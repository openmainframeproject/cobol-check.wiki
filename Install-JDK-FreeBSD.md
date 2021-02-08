[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> [[Install Java JDK (Unix and Linux)]] -> 

**Note:** We had trouble with Gradle support on FreeBSD 12.2. Dropped back to 11.3.

There are two options for a JDK: OpenJDK and Oracle JDK. If you intend to work with JetBrains IntelliJ IDEA, Eclipse IDE, or NetBeans, then you _must_ install the Oracle JDK and _not_ OpenJDK. 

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

According to this source: [https://www.freebsd.org/java/](https://www.freebsd.org/java/), a port of the Linux build is available from pkg and from ports that will run under Linux compatibility, but as of February, 2021, we did not find this item. In addition, it is unclear which version of the JDK is (was?) supported in this way. 

You could attempt to install the "Linux x64 Compress Archive" from here: [https://www.oracle.com/java/technologies/javase-jdk15-downloads.html](https://www.oracle.com/java/technologies/javase-jdk15-downloads.html) but we have not attempted it. 


