[[Home]] -> [[Developer Guide]] -> [[Apple OS X Platform Guide]]

There are two choices for the JDK - OpenJDK and Oracle JDK. If you intend to use JetBrains IntelliJ IDEA, Eclipe IDE, or NetBeans for development, you _must_ install the Oracle JDK and _not_ the OpenJDK. 

## Install Oracle JDK 

1. Open a Web browser and navigate to the [Oracle SE Downloads Page](https://www.oracle.com/java/technologies/javase-downloads.html). 
2. Choose "Oracle JDK" download. 
3. Choose "jdk_15.0.2_osx-x64_bin.dmg".
4. Accept the license agreement and press the "Download" button. . 
5. When the download is complete, double-click the .dmg file. It will open a dialog showing a .pkg file.
6. Double-click the .pkg file to start the installer. 
7. Follow the prompts until the installation is finished, and click "Close".
8. Verify the correct version of Java was installed: 

```shell 
java -version
``` 

## Install OpenJDK 

Use Homebrew to install OpenJDK. As of February, 2021, the latest version available should be 15. Check that: 

```shell 
brew search java 
``` 

The java formula has the latest version available. See if it is what you want: 

```shell 
brew info java 
``` 

As of February, 2021, we are using JDK 15 for Cobol Check development. If ```brew info java``` shows an earlier version, try this: 

```shell 
brew update 
``` 

The update may take several minutes. 

If you now have the latest version, install it with 

```shell 
brew install java 
sudo ln -sfn /usr/local/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
``` 

It's necessary to create the symbolic link manually because homebrew does not create it automatically.

Check the version that was installed: 

```shell 
java -version 
```

## Set the JAVA_HOME environment variable 

Edit or create file .profile in your user home directory. Add the following line: 

```shell 
export JAVA_HOME=$(/usr/libexec/java_home)
``` 
