[[Home]] -> [[Developer Guide]] ->

Fixed: February 11, 2021.

#### Problem 

Sonarqube runs out of Metaspace with no informative error message.

#### Solution

Workaround as of Jan 30, 2021 is (Ubuntu Linux): 

```shell
./gradlew -Dsonar.login=e1338b64579c5f8b6e2556b9d42c3f86e69914c7 -DXX:MaxMetaspaceSize=64M sonarqube

```