[[Home]] -> [[Development Guide]] -> [[Unix and Linux Development Guide]] -> 

## Gradle build 

#### List all tasks

```shell
./gradlew tasks --all
```
or 

```shell
run tasks --all
```

#### Run unit tests only 

```shell
./gradlew unitTest
```
or

```shell
run ut
```

#### Run integration tests only

```shell
./gradlew integrationTest
```
or

```shell
run it
```

#### Run all tests

```shell
./gradlew test
```
or

```shell 
run test
```

#### Build executable jar 

The jar is placed in build/libs. 

```shell
./gradlew fatJar
``` 
or

```shell
run fatJar 
``` 

#### View project properties 

```shell 
./gradlew defaultProperties 
```
or

```shell
run defaultProperties
```

#### Run the cobol-check application from build/libs

Run this from project root.

```shell
java -jar --enable-preview build/libs/cobol-check-0.0.1.jar
```
or

```shell
cobolcheck
```
