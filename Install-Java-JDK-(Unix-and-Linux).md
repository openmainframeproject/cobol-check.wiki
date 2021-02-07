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
* [[Install JDK FreeBSD]]




