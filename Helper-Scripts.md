[[Home]] -> [[Developer Guide]] ->  

## Helper scripts - Linux/Unix

### Gradle helper script 

This project uses gradle for builds. 

The script named ```run``` wraps ```./gradlew``` for convenience. 

#### Run unit tests 

```shell 
run ut 
``` 

#### Run integration tests 

Depends on unit tests.

```shell 
run it
``` 

#### Create executable jar 

Depends on integration tests.

```shell
run fatJar
```

#### Run approval test 

Depends on fatJar task.

```shell
run approvalTest 
``` 

#### Prepare distribution archive 

Depends on fatJar task.

```shell
run prepareDistribution 
``` 

### Run a Sonar scan 

```shell 
sonar-scan 
```

### Pad lines in a file to 80 chars for upload to z/OS 

```shell
pad
```

### Run all COBOL tests locally

```shell
testCOBOLtests.cmd
```
