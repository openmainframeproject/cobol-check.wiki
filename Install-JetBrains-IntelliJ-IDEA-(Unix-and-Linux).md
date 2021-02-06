[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

**Note:** To use JetBrains IntelliJ IDEA, you _must_ install the Oracle JDK and _not_ the OpenJDK.

## CentOS/Fedora Linux 

Open a Web browser and visit [JetBrains](https://www.jetbrains.com). Navigate to Developer Tools and choose the variant of IntelliJ IDEA you want (paid or community). The community edition is sufficient for working on the Cobol Check project. 

Extract the distribution archive and locate it where you please. Note the filenames shown in the example below may differ in your case.

```shell 
cd [your download directory] 
tar xvf ideaIC-2020.3.2.tar.gz
sudo mv idea-IC-203.7148.57 /opt 
sudo ln -s /opt/idea-IC-203.7148.57/bin/idea.sh /usr/bin/idea 
```

## Ubuntu Linux 

