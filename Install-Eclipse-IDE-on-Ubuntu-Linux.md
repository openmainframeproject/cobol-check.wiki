[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

This document was last updated on February 12, 2021.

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

