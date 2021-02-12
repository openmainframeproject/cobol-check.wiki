[[Home]] -> [[Developer Guide]] -> 

The Cobol Check development team has verified the following platforms can support development of Cobol Check. This means: 

- Git client 
- Gradle 6.7.1 or 6.8.2 (not 7.x yet) 
- JDK 1.8 
- A Cobol compiler 
- Development tools (IDE, editor) 

| Arch   | OS              | OS Version   | JDK      | JDK Ver | Cobol Compiler | Compiler Ver | IDE/Editor              | Remarks |
| ------ | --------------- | ------------ | -------- | ------- | -------------- | ------------ | ----------------------- | -------
| amd64  | Apple OS X      | 10           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Apple OS X      | 10           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Apple OS X      | 10           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             |
| amd64  | Apple OS X      | 10           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Apple OS X      | 10           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Apple OS X      | 10           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             |
| amd64  | Fedora Linux    | 33           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Fedora Linux    | 33           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Fedora Linux    | 33           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             |
| amd64  | Fedora Linux    | 33           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             |
| amd64  | Fedora Linux    | 33           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Fedora Linux    | 33           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Fedora Linux    | 33           | Oracle   | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | Fedora Linux    | 33           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | Fedora Linux    | 33           | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | FreeBSD Unix    | 12.2-RELEASE | Oracle   | 1.8     | GnuCOBOL       | 3.1          | VSCode                  | \[1\]
| amd64  | FreeBSD Unix    | 12.2-RELEASE | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | VSCode                  | \[1\]
| amd64  | FreeBSD Unix    | 12.2-RELEASE | Oracle   | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | FreeBSD Unix    | 12.2-RELEASE | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | Ubuntu Linux    | 20.04.2TS    | Oracle   | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | Oracle   | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             | 
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             | 
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | Oracle   | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | Oracle   | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | Ubuntu Linux    | 20.04.2 LTS  | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | Ubuntu Linux    | 18.04 LTS    | Oracle   | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Ubuntu Linux    | 18.04 LTS    | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | IntelliJ IDEA Community |
| amd64  | Ubuntu Linux    | 18.04 LTS    | Oracle   | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             | 
| amd64  | Ubuntu Linux    | 18.04 LTS    | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | Eclipse IDE             | 
| amd64  | Ubuntu Linux    | 18.04 LTS    | Oracle   | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Ubuntu Linux    | 18.04 LTS    | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | VSCode                  |
| amd64  | Ubuntu Linux    | 18.04 LTS    | Oracle   | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
| amd64  | Ubuntu Linux    | 18.04 LTS    | OpenJDK  | 1.8     | GnuCOBOL       | 3.1          | NeoVim                  |
      
Remarks: 

* \[1\] Extremely sluggish response; Java extensions may not be working properly - it does not recognize test methods and cannot run individual test cases; Gradle extensions may not be working properly - it cannot run Gradle tasks. This setup more-or-less "works" but is not recommended. With these issues, VSCode does not offer any usability or productivity advantages over NeoVim on FreeBSD.

See [[Platform Certification]]