[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

## CentOS/Fedora Linux


### Problem installing with snap

Snap install: 

```shell 
sudo dnf install snapd 
sudo ln -s /var/lib/snapd/snap /snap
sudo snap search eclipse
sudo snap install --classic eclipse
```

#### Problem 1: Reliability

When we attempted to set up a Fedora instance for development, the Eclipse IDE repeatedly died for no apparent reason, at different times, with no obvious pattern. We conclude this is not a reliable development setup. But if you know how to make it work or you wish to solve the problem, here are the installation instructions.

#### Problem 2: JDK 15 support

The snap version of Eclipse IDE does not support JDK 15. As of February 2021, the version in snap only supports up to JDK 13.

### Problems 3: Usability

The first time you start the Eclipse IDE, it displays a dialog asking whether you want to accept its default workspace and/or use the workspace by default on each startup. However, on Fedora this dialog box is truncated on the right side. The only practical way to continue is to press Enter and, if you wish, change the default workspace later. 

### Fix (CentOS/Fedora)

Do not install Eclipse IDE with snap. Use the Eclipse Installer instead. Download the installer from: [https://www.eclipse.org/downloads/packages/installer](https://www.eclipse.org/downloads/packages/installer).

## Ubuntu Linux

If you install Eclipse from the standard repositories like this...

```shell 
sudo apt install eclipse 
``` 

...the installed version will not start. Startup fails due to this bug: [unresolved bug](https://bugs.launchpad.net/ubuntu/+source/eclipse/+bug/1754886). 

If you install using snap like this, the IDE seems to work:

```shell 
sudo apt install snapd 
sudo ln -s /var/lib/snapd/snap /snap
sudo snap search eclipse
sudo snap install --classic eclipse
```



