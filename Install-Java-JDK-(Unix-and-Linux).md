[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->

This document was last updated on February 11, 2021. 

JDK version for Cobol Check development: 1.8

Two alternatives are available: 

- OpenJDK (open source)
- Oracle JDK (commercial)

## General

When upgrading Java, remember to change the build.gradle file:

```shell
java {
    sourceCompatibility = JavaVersion.VERSION_1_8
    targetCompatibility = JavaVersion.VERSION_1_8
}
```

and the .travis.yml file (check [Travis docs](https://docs.travis-ci.com/) to see if you need this section in the yml file, and if so what to type there).

```shell 
jdk:
  - openjdk11
```

## Installation guides

* [[Install JDK CentOS Fedora]] 
<!-- needs GnuCOBOL install that works * [[Install JDK Solus]] -->
* [[Install JDK Ubuntu]]
* [[Install JDK FreeBSD]]




