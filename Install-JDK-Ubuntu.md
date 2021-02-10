[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> [[Install Java JDK (Unix and Linux)]] -> 

**Note:** If you intend to use JetBrains IntelliJ IDEA, the Eclipse IDE, or NetBeans for development, you _must_ install the Oracle JDK and _not_ OpenJDK.

#### OpenJDK (Ubuntu 20.04.2) 



#### OpenJDK (Ubuntu 18.04) 

Java 15 is in the standard repositories. If you need a version not in the standard repositories, follow the procedure described for CentOS/Fedora Linux.

```shell 
sudo apt install openjdk-15-jdk 
``` 

The JAVA_HOME environment variable must be set to point to JDK 15. By default, it will be 

```shell 
/usr/lib/jvm/java-15-oracle
```

#### Oracle JDK (Ubuntu Linux)

Follow the procedure described in [[Install JDK CentOS Fedora]].

