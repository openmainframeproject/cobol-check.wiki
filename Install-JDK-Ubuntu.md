[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> [[Install Java JDK (Unix and Linux)]] -> 

**Note:** If you intend to use JetBrains IntelliJ IDEA, the Eclipse IDE, or NetBeans for development, you _must_ install the Oracle JDK and _not_ OpenJDK.

#### OpenJDK (Ubuntu 20.04.2) 

OpenJDK is no longer distributed in the same way as before. 

1. Download the appropriate distribution from [Oracle](https://jdk.java.net). 

2. Create destination directory: 

```shell
sudo mkdir -p /usr/lib/java 
``` 

3. Extract the distribution archive into the destination directory:

```shell 
sudo tar xvf openjdk-15.0.2_linux-aarch64_bin.tar.gz -C /usr/lib/java
```

4. Edit the /etc/environment file as sudo. Add the jdk directory to the PATH.

```shell 
PATH="whatever-was-there-before:/usr/lib/java/jdk-15.0.2/"
```

5. Update alternatives

```shell 
sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/java/jdk-15.0.2/bin/java" 0 
sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/java/jdk-15.0.2/bin/javac" 0 
sudo update-alternatives --install "/usr/bin/javap" "javap" "/usr/lib/java/jdk-15.0.2/bin/javap" 0 
sudo update-alternatives --set java /usr/lib/java/jdk-15.0.2/bin/java 
sudo update-alternatives --set javac /usr/lib/java/jdk-15.0.2/bin/javac 
sudo update-alternatives --set javap /usr/lib/java/jdk-15.0.2/bin/javap 
```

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

