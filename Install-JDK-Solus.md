[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> [[Install Java JDK (Unix and Linux)]] ->

This document was last updated on February 13, 2021.

You need at least JDK 11 for compatibility with Gradle. Configure your IDE or text editor for Java 1.8 compliance.

```shell 
sudo eopkg install openjdk-11 openjdk-11-devel
```

Set environment variables in ~/.profile: 

```shell 
export JAVA_HOME=/usr/lib64/openjdk-11
export PATH=$PATH:$JAVA_HOME/bin
``` 

#### Oracle JDK  

1. Open a web browser and navigate to [Oracle Java SE Downloads](https://www.oracle.com/java/technologies/javase-downloads.html). 
2. Find the version of the JDK you want and navigage to "JDK Downloads". 
3. Choose the distribution for your architecture.
4. Accept the license agreement.
5. Download the archive. 

From there, the procedure is the same as for installing OpenJDK except for the directory names.  
