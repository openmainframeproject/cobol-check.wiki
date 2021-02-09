[[Home]] -> [[Developer Guide]] -> 

The Cobol Check development team has verified the following platforms can support development of Cobol Check. This means: 

- Git client 
- Gradle 6.7.1 or 6.8.2 (not 7.x yet) 
- JDK 15 
- A Cobol compiler 
- Development tools (IDE, editor) 

| Arch   | OS              | OS Version | JDK      | JDK Ver | Compiler | Compiler Ver | IDE/Editor    | 
| ------ | --------------- | ---------- | -------- | ------- | -------- | ------------ | ------------- | 
| amd64  | Apple OS X      | 10         | Oracle   | 15      | GnuCOBOL | 3.1          | IntelliJ IDEA |
| amd64  | Ubuntu Linux    | 18.04 LTS  | Oracle   | 15      | GnuCOBOL | 3.1          | IntelliJ IDEA |
| amd64  | Ubuntu Linux    | 18.04 LTS  | Oracle   | 15      | GnuCOBOL | 3.1          | Eclipse IDE   | 
| amd64  | Ubuntu Linux    | 18.04 LTS  | Oracle   | 15      | GnuCOBOL | 3.1          | VSCode        | 
| amd64  | Ubuntu Linux    | 18.04 LTS  | OpenJDK  | 15      | GnuCOBOL | 3.1          | VSCode        | 
      
## Platform Certification 

### Developer Platforms 

A Cobol Check team member does the following: 

1. Clone the Cobol Check repo
2. Run ./run clean test 

Without requiring any additional setup actions, the build runs clean. 

### User Platforms 

A Cobol Check team member does the following: 

1. Download the latest Cobol Check distribution for the platform. 
2. Expand the distribution archive. 
3. Run the samples: 

```shell 
./cobolcheck -p ALPHA NUMBERS 
``` 

Without requiring any additional setup actions, the samples run properly. 
