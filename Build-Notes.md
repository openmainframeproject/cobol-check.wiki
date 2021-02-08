[[Home]] -> [[Developer Guide]] ->  

This project uses gradle for builds. 

#### Helper script 

The helper script named ```run``` wraps ```./gradlew``` for convenience. 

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

