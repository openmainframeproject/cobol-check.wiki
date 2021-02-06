[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

## Recommendation 

We recommend you prepend the PATH variable with "." so that scripts in the current working directory will be found. This eliminates the need to type "./" in front of the helper scripts.

## Scripts

#### cobolcheck

Run the cobol-check application (after creating the jar with _run fatJar_). This script assumes it is running from the project root and the executable jar is located in build/libs.

```shell
cobolcheck
```

#### pad

Pad each line of a text file to 80 characters plus a newline 

```shell
pad infile outfile 
```

#### run

Shorthand for running Gradle builds. It's a wrapper for

```shell
./gradlew [options]
```

Run unit tests only 

```shell
run ut
```

Run integration tests only 

```shell
run it
```

Run approval test

```shell 
run approvalTest
``` 

Run any other Gradle command

```shell
run taskname
```

Run jacoco test coverage 

```shell
run jacocoTestReport 
```

Run jacoco test coverage verification 

```shell
run jacocoTestCoverageVerification
```

#### sonar-scan 

Run a SonarQube scan.

```shell 
sonar-scan 
```

The sonar-scan script wraps a long command line to avoids certain runtime errors that are likely when you run the ```sonarqube``` Gradle task without these command line arguments.

```shell
./gradlew -Dsonar.login=e1338b64579c5f8b6e2556b9d42c3f86e69914c7 -DXX:MaxMetaspaceSize=64M sonarqube
```
