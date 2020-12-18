[[Home]] -> [[Development Guide]] -> [[Unix and Linux Development Guide]] -> 

Files from the proof-of-concept project https://github.com/neopragma/cobol-unit-test are included in this project:

```
./cobol-check/
  |
  +-- cobol-unit-test/
        |
        +-- [shell scripts]
        |
        +-- src/
              |
              +-- main/
              |     | 
              |     +-- cobol/ 
              |           | 
              |           +-- [sample programs] 
              |           | 
              |           +-- ZUTZCPC.CBL 
              |           | 
              |           +-- SUBPROGD.CBL 
              |           |
              |           +-- CICSDRIV.CBL
              | 
              +-- test/ 
                    |  
                    +-- cobol/ 
                    |     |
                    |     + unit-tests/ 
                    | 
                    +-- resources/ 
                          | 
                          +-- [files for sample tests] 
```

The cobol-unit-test directory contains a copy of the proof-of-concept project as of its most recent update. It may be useful as a check against the original functionality during the present state of development of cobol-check. 

The project depends on Bash 4 and Gnu getopt.

To run the sample unit tests from the proof of concept project: 

Edit _envvars_ and adjust the settings for your local development environment.

```shell 
cd cobol-unit-test
. envvars
compile ZUTZCPC 
compile SUBPROGD
compile CICSDRIV 
run-examples 
```
We can use the same example Cobol programs to verify the functionality in cobol-check works as expected. 
