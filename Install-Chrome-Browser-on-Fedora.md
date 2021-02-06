[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] ->   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

Install Google Chrome browser on CentOS/Fedora Linux. 

```shell 
sudo dnf install fedora-workstation-repositories
sudo dnf config-manager --set-enabled google-chrome
sudo dnf install google-chrome-stable
```

When warned about importing Linux Signing Package Key and Authority, reply y. 
