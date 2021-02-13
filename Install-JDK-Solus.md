[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> [[Install Java JDK (Unix and Linux)]] ->

This document was last updated on February 13, 2021.

```shell 
sudo eopkg install openjdk-8 openjdk-8-devel
```



Set alternatives to refer to the new version: 

```shell 
cd /opt/jdk-15.0.2 
alternatives --install /usr/bin/java java /opt/jdk-15.0.2/bin/java 2
alternatives --install /usr/bin/jar jar /opt/jdk-15.0.2/bin/jar 2
alternatives --install /usr/bin/javac javac /opt/jdk-15.0.2/bin/javac 2
alternatives --set java /opt/jdk-15.0.2/bin/java
alternatives --set jar /opt/jdk-15.0.2/bin/jar
alternatives --set javac /opt/jdk-15.0.2/bin/javac
``` 

Set environment variables in ~/.profile: 

```shell 
export JAVA_HOME=/usr/lib64/openjdk-8
export PATH=$PATH:$JAVA_HOME/bin
``` 

#### Oracle JDK  

1. Open a web browser and navigate to [Oracle Java SE Downloads](https://www.oracle.com/java/technologies/javase-downloads.html). 
2. Find the version of the JDK you want and navigage to "JDK Downloads". 
3. Choose the distribution for your architecture.
4. Accept the license agreement.
5. Download the archive. 

From there, the procedure is the same as for installing OpenJDK except for the directory names.  
