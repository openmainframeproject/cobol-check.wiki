[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->

Fixed: February 11, 2021.

#### Problem

Version 3.0 of SonarQube does not handle Java 14 Records. It gets very confused, throws NullPointerException, and issues error messages that have nothing to do with the problem. 

#### Solution

With the backport to Java 1.8 to accommodate version limitations on zSeries, this problem is moot. 

#### Problem 

Sonarqube runs out of Metaspace with no informative error message.

#### Solution

Workaround as of Jan 30, 2021 is (Ubuntu Linux): 

```shell
./gradlew -Dsonar.login=e1338b64579c5f8b6e2556b9d42c3f86e69914c7 -DXX:MaxMetaspaceSize=64M sonarqube

```