[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] ->   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->    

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
sudo snap search eclipse
sudo snap install --classic code
```

## Ubuntu Linux 

Install using snap. 

```shell 
sudo apt install snapd 
sudo ln -s /var/lib/snapd/snap /snap
sudo snap search eclipse
sudo snap install --classic code
```

## FreeBSD 

#### Via pkg 

```shell 
pkg install vscode 
``` 

