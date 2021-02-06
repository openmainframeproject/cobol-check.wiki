[[Home]] -> [[Developer Guide]] ->

This document was last updated on February 6, 2021. 

JDK version for Cobol Check development: 15

Two alternatives are available: 

- OpenJDK (open source)
- Oracle JDK (commercial)

## General

When upgrading Java, remember to change the build.gradle file:

```shell
java {
    sourceCompatibility = JavaVersion.VERSION_15
    targetCompatibility = JavaVersion.VERSION_15
}
. . .
tasks.withType(Test) {
    jvmArgs += "--enable-preview"
}
tasks.withType(JavaExec) {
    jvmArgs += "--enable-preview"
}
```

and the .travis.yml file: 

```shell 
jdk:
  - openjdk15
```

## Installation guides

### CentOS/Fedora Linux 

Check to see if the desired version of Java is available from standard repositories:

```shell
dnf search openjdk 
```

If it is available you can follow the instructions in the [Fedora documentation](https://docs.fedoraproject.org/en-US/quick-docs/installing-java/)

Otherwise, you can download the distribution archive from [the jdk.net site](https://jdk.java.net/15/) or download it via wget. Commands shown in this section are done as root or sudo.

```shell 
cd /tmp 
https://download.java.net/java/GA/jdk15.0.2/0d1cfde4252546c6931946de8db48ee2/7/GPL/openjdk-15.0.2_linux-x64_bin.tar.gz
```

Extract the archive (change the filename as appropriate): 

```shell 
tar xzf openjdk-15.0.2_linux-x64_bin.tar.gz
``` 

Relocate to /opt:

```shell 
mv jdk-15.0.2 /opt
```

Set alternatives to refer to the new version: 

```shell 
cd /opt/jdk-15.0.2 
alternatives --install /usr/bin/java java /opt/jdk-15.0.2/bin/java 2/opt/jdk1.8.0_241/bin/java 2 
alternatives --install /usr/bin/jar jar /opt/jdk-15.0.2/bin/jar 2
alternatives --install /usr/bin/javac javac /opt/jdk-15.0.2/bin/javac 2
alternatives --set java /opt/jdk-15.0.2/bin/java
alternatives --set jar /opt/jdk-15.0.2/bin/jar
alternatives --set javac /opt/jdk-15.0.2/bin/javac
``` 

Set environment variables, for instance in ~/.bashrc: 

```shell 
export JAVA_HOME=/opt/jdk-15.0.2/
export JRE_HOME=/opt/jdk-15.0.2/jre/
export PATH=$PATH:$JAVA_HOME/bin
``` 

### Ubuntu Linux 

#### Install OpenJDK 15

```shell 
sudo apt install openjdk-15-jdk 
``` 

The JAVA_HOME environment variable must be set to point to JDK 15. By default, it will be 

```shell 
/usr/lib/jvm/java-15-oracle
```





