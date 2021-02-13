[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->    

This document was last updated on February 11, 2021.

## Extensions 

After installing by one of the methods documented below, start Code and install the following extensions: 
- Java Extension Pack - several extensions to facilitate working with Java source 
- Gradle Extension Pack - extensions to simplify working with Gradle
- Git Extension Pack - extensions to connect VSCode with Github
- COBOL (bitlang) - syntax highlighting and autocompletion for Cobol source

## CentOS/Fedora Linux 

Install using snap. 

```shell 
sudo dnf install snapd 
sudo ln -s /var/lib/snapd/snap /snap
sudo snap search code
sudo snap install --classic code
```

## FreeBSD Unix

Install using pkg:

```shell 
pkg install vscode 
``` 

## Mint Linux 

The standard way to install VSCode on Linux is through snap. For reasons explained by [Clem Lefebre](https://blog.linuxmint.com/?p=3906) of the Mint project, Mint actively discourages the use of snap. If you insist, you can [install snap on Mint](https://fossbytes.com/how-to-enable-snap-and-install-snap-packages-on-linux-mint-20/) by jumping through a few hoops, but for the purpose of supporting Cobol Check it is probably not worth the effort. Instead, install VSCode using apt: 

```shell 
sudo apt update
sudo apt install software-properties-common apt-transport-https
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code
```

## Ubuntu Linux 

Install using snap. 

```shell 
sudo apt install snapd 
sudo ln -s /var/lib/snapd/snap /snap
sudo snap search code
sudo snap install --classic code
```
