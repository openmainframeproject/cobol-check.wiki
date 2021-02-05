[[Home]] -> [[Developer Guide]] -> [[Microsoft Windows Platform Guide]] -> [[Windows Development Environment Setup]] ->

There are two options for developing Cobol Check on Microsoft Windows: 

- Native Microsoft Windows environment 
- Windows Subsystem for Linux (WSL) 

This document is about setting up the development environment under "native" Microsoft Windows. If you want to use WSL, then you can refer to the [[Unix and Linux Platform Guide]] for guidance. 

**Note:** We are not interested in dictating the development environment you should use, but be advised there are several speed-bumps and gotchas in configuring Windows as a development environment for this project. Unless you are _deeply_ comfortable with Windows, including dealing with obscure configuration issues, we recommend you work on Windows WSL or a Linux instance. **We cannot help you with Windows configuration. We cannot help you with Windows product installation problems.** 

## What you need 

These instructions assume you are using Microsoft Windows 10.

You need the following tools to help with development of Cobol Check:

- Git client - to access the project repository on Github.
- Java JDK - to compile and run Cobol Check code. 
- Gradle - to run builds.
- Cobol compiler - to compile and run the test programs Cobol Check produces.
- IDE or text editor - to modify source code. The focus is on Java code, as Cobol Check itself is written in Java.

## Git client 

**Note:** If your IDE or text editor includes Git support, there is no need to install a Git client separately. 

Many Git clients are available for Microsoft Windows. There are basically two ways to go: You can use an IDE extension or plug-in that provides SCM support, or you can install a separate program to interact with Git. With the latter option, you can use a command-line tool or a GUI-based one. 

We have no particular preferences or recommendations for a Git client. Regarding SCM support in IDEs, all the mainstream IDEs and smart editors that are practical for working in Java offer plug-ins or extensions for Git. Regarding standalone Git clients, one GUI client that has very good reviews as of this writing is SmartGit from [Syntevo](https://www.syntevo.com/). If you prefer a command-line client, you can download the basic one from [git-scm.com](https://git-scm.com/download/win).

**Note:** Whatever Git client you choose, please be sure to use the setting to "checkout Windows-style, commit Unix-style line endings".

After completing the installation, view the release notes (probably available at file:///C:/Program%20Files/Git/ReleaseNotes.html assuming you accepted the default install location) and make any configuration changes necessary for your environment.

## Java JDK 

Cobol Check is written in Java version 14 with preview features enabled. You have two choices: The official Oracle JDK or OpenJDK. We have no preference or specific recommendation. Here is an article that shows you how to install either: 

- [Install JDK 14 (OpenJDK and Oracle JDK)](https://www.codejava.net/java-se/download-and-install-jdk-14-openjdk-and-oracle-jdk). 

**Note:** Java 14 is not the latest stable version of Java. We would like to move to a more recent version, but we have to be cognizant of which version will work on z/OS. It is possible we will have to move backward, to Java 8. That is to be determined. For the present, development is being done on Java 14 and we are using the preview feature, Java Records.

## Gradle

The Cobol Check project is set up to use Gradle as the build tool. 

- [How to install gradle on Windows 10](https://www.onlinetutorialspoint.com/gradle/how-to-install-gradle-on-windows-10.html) 

**Note:** We are currently using Gradle 6.7.1, and our build script uses deprecated features that prevent our moving to Gradle 7. We have plans to upgrade to Gradle 7, but for the moment if you want to work with the project as it comes to you from Github, you will need Gradle 6.

## Cobol compiler 

Although Cobol Check is written in Java, you will need a Cobol compiler to work with it, as it generates Cobol source code containing test code that it produces by parsing test suites. Commercial Cobol compilers and IDEs are available, and their number is growing; we will not attempt to keep up with those developments on this page. If you have access to such tools, they will be fine for the purpose of contributing to Cobol Check. 

### GnuCOBOL from the GNU project

There is also a free Cobol compiler, GnuCOBOL, that works well. Downloads and installation instructions are available from the [GnuCOBOL home page](https://gnucobol.sourceforge.io/). 

**Note:** GnuCOBOL binary distributions are packaged in 7-zip format. If you visit the 7-zip site, you will probably get a security scam that locks up your browser, causing you to have to kill it via Task Manager. There are also scams connected with the popular Winzip product. Instead, look for "7Z Opener" on the Microsoft Store site. We do not understand the rationale for the GnuCOBOL team to package the product using a non-standard archive format. 

**Note 2:** The distribution archive contains Unix-style sources and makefile definitions. It is intended to be installed using Cygwin or MinGW. It is not a "native" Windows application. **We have not been successful in installing GnuCOBOL by this method.**

### GnuCOBOL from Arnold Trembley 

Arnold Trembley prepares Windows installers for GnuCOBOL. You can find various packagings of GnuCOBOL on [https://www.arnoldtrembley.com/GnuCOBOL.htm](https://www.arnoldtrembley.com/GnuCOBOL.htm). 

We have been successful in installing GnuCOBOL this way. However, this method depends on a third party - Arnold - who may or may not continue to provide this service indefinitely. In addition, one must rename the downloaded file from .7z to .exe to run the installer. If your organization (or you, personally) block downloads of executables for security reasons, then this method will not be acceptable. 

We consider this another reason not to use Windows for development on this project.

## IDE or text editor 

Many products are available that can support Java development. The primary development setup for Cobol Check uses JetBrains IntelliJ IDEA. If you prefer a different stack for working with Java, there are no blockers preventing you from using another IDE or editor. 

### IntelliJ IDEA 

Go to the [JetBrains site](https://www.jetbrains.com) and follow links to "Developer Tools" and "IntelliJ IDEA". Choose the Community Edition or a paid version, as you prefer. The download link will download an executable installer which you can run as per usual. 

### Eclipse 

Go to the [Eclipse installer page](https://www.eclipse.org/downloads/packages/installer) and follow the instructions to download the installer. When you run the installer, it will prompt you for a particular version of Eclipse, tailored for different kinds of development. For Cobol Check development, you need the "Eclipse IDE for Java Developers". However, if you already use Eclipse and have one or more other versions installed, you can use whatever version you have. 

### VSCode Coding Pack for Java (this does not work)

Due to the rising popularity of VSCode as a Java development tool, there is now a Windows installer for VSCode that includes Java extensions. Look for the download link on [this blog](https://devblogs.microsoft.com/java/announcing-visual-studio-code-java-installer/). The package includes the VSCode editor and several Java extensions. According to the documentation, you can do a fresh install or modify an existing instance of VSCode. Also according to the documentation, this installer will download a JDK as well as the other components necessary for Java development. 

**Note:** Were were not successful in using this method. The installer chokes on more than one of its own downloads. When we tried it, it did not come close to working. Everything it tried to do failed. 

### VSCode standard install (this does not work)

Go to the [VSCode site](https://code.visualstudio.com) and choose the download appropriate for your system. The installer will almost immediately emit the message, "The application was unable to start correctly (0xc0000142). Click OK to close the application." This is an indication that you should do your development work on Linux or WSL. 

**Note:** We were not successful in using this method. The installer cannot start. Reason unknown. 








