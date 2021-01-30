[[Home]] -> [[Developer Guide]] ->

## z/OS as a user platform

As of this writing (December, 2020), the cobol-check tool has never been compiled or tested on a zOS system. Initial development efforts are aimed at implementing the functionality of [cobol-unit-test](https://github.com/neopragma/cobol-unit-test) under Linux. At that point, we want to extend the product to run on Unix, Windows, zOS, and possibly OS X. 

z/OS is a primary target platform for users of Cobol Check, but it is not the intent of the project team that people use z/OS as a development platform for the Cobol Check tool itself. We have not attempted this and do not recommend it, but if you are keen then here are some references we found on the subject. Good luck.

## Gradle on z/OS 

- [Using VSCode and Gradle for z/OS Java Development](https://medium.com/@kalebporter/using-vscode-and-gradle-for-z-os-java-development-b1e52e744c73)
- [Tips on using gradle in a z/OS environment (without the daemon)](https://github.com/gradle/gradle/issues/3320)




Related IBM documentation

* [IBM JZOS Toolkit API Docs](https://www.ibm.com/support/knowledgecenter/SSYKE2_7.0.0/com.ibm.java.zsecurity.api.70.doc/com.ibm.jzos/index.html)
* [IBM JZOS Batch Launcher and Toolkit](https://www.ibm.com/support/knowledgecenter/en/SSYKE2_8.0.0/com.ibm.java.zsecurity.80.doc/zsecurity-component/jzos.html)
* [JZOS Sample Code on GitHub](https://github.com/zsystems/java-samples) 

