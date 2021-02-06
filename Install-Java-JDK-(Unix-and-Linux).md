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

### Fedora Linux 

- [Fedora Linux (general)](https://docs.fedoraproject.org/en-US/quick-docs/installing-java/)
- [Fedora Linux (JDK 15)]() 

### Ubuntu Linux 

#### Install OpenJDK 15

```shell 
sudo apt install openjdk-15-jdk 
``` 

The JAVA_HOME environment variable must be set to point to JDK 15. By default, it will be 

```shell 
/usr/lib/jvm/java-15-oracle
```





