[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->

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

* [[Install JDK CentOS Fedora]] 
* [[Install JDK Ubuntu]]


### Ubuntu Linux 

#### OpenJDK (Ubuntu Linux) 

**Note:** If you intend to use JetBrains IntelliJ IDEA, the Eclipse IDE, or NetBeans for development, you _must_ install the Oracle JDK and _not_ OpenJDK.

Java 15 is in the standard repositories. If you need a version not in the standard repositories, follow the procedure described above for CentOS/Fedora Linux.

```shell 
sudo apt install openjdk-15-jdk 
``` 

The JAVA_HOME environment variable must be set to point to JDK 15. By default, it will be 

```shell 
/usr/lib/jvm/java-15-oracle
```

#### Oracle JDK (Ubuntu Linux)

Follow the procedure described above for CentOS/Fedora Linux.





