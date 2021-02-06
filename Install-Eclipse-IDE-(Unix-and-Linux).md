[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

## CentOS/Fedora Linux

Install using snap. 

```shell 
sudo dnf install snapd 
sudo ln -s /var/lib/snapd/snap /snap
sudo snap search eclipse
sudo snap install eclipse
```

The first time you start the Eclipse IDE, it displays a dialog asking whether you want to accept its default workspace and/or use the workspace by default on each startup. However, on Fedora this dialog box is truncated on the right side. The only practical way to continue is to press Enter and, if you wish, change the default workspace later. 