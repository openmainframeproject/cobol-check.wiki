[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] ->   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->    

## Extensions 

After installing by one of the methods documented below, start Code and install the following extensions: 
- Java Extension Pack
- Gradle Extension Pack
- Git Extension Pack

## Recommendation 

We recommend you prepend the PATH variable with "." so that scripts in the current working directory will be found. This eliminates the need to type "./" in front of the [[Helper Scripts]].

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
