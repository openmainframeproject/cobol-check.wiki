[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

This document was last updated on February 12, 2021.

## FreeBSD Unix

Open a Web browser and visit [JetBrains](https://www.jetbrains.com). Navigate to Developer Tools and choose the variant of IntelliJ IDEA you want (paid or community). The community edition is sufficient for working on the Cobol Check project. 

IntelliJ IDEA requires at least JDK 11 to run. See [[Install JDK FreeBSD]]. After installing IDEA, configure the project to use compatibility level 1.8. 

Extract the distribution archive and locate it where you please. Note the filenames shown in the example below may differ in your case.

```shell 
su
[password]
cd [your download directory] 
tar xvf ideaIC-2020.3.2.tar.gz
mv idea-IC-203.7148.57 /opt 
ln -s /opt/idea-IC-203.7148.57/bin/idea.sh /usr/bin/idea 
```
