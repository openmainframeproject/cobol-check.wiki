[[Home]] -> [[Development Guide]] -> [[Unix and Linux Development Guide]] -> 

#### pad - pad each line of a text file to 80 characters plus a newline 

```shell
pad infile outfile 
```

#### run - shorthand for running Gradle builds 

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

Run a SonarQube scan 

```shell 
sonar-scan 
```

Run any other Gradle command

```shell
run taskname
```

Run the cobol-check application (after creating the jar with _run fatJar_). This script assumes it is running from the project root and the executable jar is located in build/libs.

```shell
cobolcheck
```

