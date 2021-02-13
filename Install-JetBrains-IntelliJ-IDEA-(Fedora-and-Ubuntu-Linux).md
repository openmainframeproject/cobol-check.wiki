[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] -> 

This document was last updated on February 12, 2021.

## CentOS/Fedora, Ubuntu, Mint Linux 

Open a Web browser and visit [JetBrains](https://www.jetbrains.com). Navigate to Developer Tools and choose the variant of IntelliJ IDEA you want (paid or community). The community edition is sufficient for working on the Cobol Check project. 

Extract the distribution archive and locate it where you please. Note the filenames shown in the example below may differ in your case.

```shell 
cd [your download directory] 
tar xvf ideaIC-2020.3.2.tar.gz
sudo mv idea-IC-203.7148.57 /opt 
sudo ln -s /opt/idea-IC-203.7148.57/bin/idea.sh /usr/bin/idea 
```

## Mint Linux 

You may need to create a desktop file and icon for IntelliJ IDEA on Linux Mint. Put the files in /usr/share/applications. IDEA will then show up in the system menu under "Programming". Otherwise, you will have to start IDEA from a command line.

```shell
[Desktop Entry]
Encoding=UTF-8
Version=1.0
Type=Application
Categories=Development;IDE
Terminal=false
Exec=/usr/bin/idea
Name=IntelliJ IDEA
Icon=/usr/share/applications/intellij-idea-icon.png
``` 


