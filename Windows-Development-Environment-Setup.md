[[Home]] -> [[Developer Guide]] -> [[Microsoft Windows Platform Guide]] -> [[Windows Development Environment Setup]] ->

This document was last updated on February 24, 2021.

There are two options for developing Cobol Check on Microsoft Windows: 

- Native Microsoft Windows environment 
- Windows Subsystem for Linux (WSL) 

This document is about setting up the development environment under "native" Microsoft Windows. If you want to use WSL, then you can refer to the [[Unix and Linux Platform Guide]] for guidance. If you install Ubuntu under WSL, the instructions will be the same as for other Ubuntu installations.

## What you need 

These instructions assume you are using Microsoft Windows 10.

You need the following tools to help with development of Cobol Check:

- Git client - to access the project repository on Github.
- Java JDK - to compile and run Cobol Check code. 
- Gradle - to run builds.
- Cobol compiler - to compile and run the test programs Cobol Check produces.
- IDE or text editor - to modify source code. Cobol Check is written in Java, not Cobol, so you need a tool that is suitable for working with Java.

## Git client 

**Note:** If your IDE or text editor includes Git support, there is no need to install a Git client separately. 

If you are comfortable working on the command line, then all you need is git. It comes with command-line support. You can get this from the Git for Windows project at [https://git-scm.com/download/win](https://git-scm.com/download/win).

Many Git clients are available for Microsoft Windows. There are basically two ways to go: You can use an IDE extension or plug-in that provides SCM support, or you can install a separate program to interact with Git. With the latter option, you can use a command-line tool or a GUI-based one. 

We have no particular preferences or recommendations for a Git client. Regarding SCM support in IDEs, all the mainstream IDEs and smart editors that are practical for working in Java offer plug-ins or extensions for Git. Regarding standalone Git clients, one GUI client that has very good reviews as of this writing is SmartGit from [Syntevo](https://www.syntevo.com/). If you prefer a command-line client, you can download the basic one from [git-scm.com](https://git-scm.com/download/win).

**Note:** Whatever Git client you choose, please be sure to use the setting to "checkout Windows-style, commit Unix-style line endings".

After completing the installation, view the release notes and make any configuration changes necessary for your environment.

## Java JDK 

Cobol Check is written to run on Java 1.8 JREs because that is the level supported on z/OS. JDKs for 1.8 may or may not be available, as it is a pretty old release. If you work with a newer release, be sure to set your IDE or editor for 1.8 compatibility. 

You have two choices: The official Oracle JDK or OpenJDK. We have no preference or specific recommendation. 

- [Install Oracle JDK on Windows](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-microsoft-windows-platforms.html#GUID-A7E27B90-A28D-4237-9383-A58B416071CA)
- [Install OpenJDK on Windows](https://developers.redhat.com/openjdk-install) 

## Gradle

The Cobol Check project is set up to use Gradle as the build tool. 

If you clone the Cobol Check repository and import the project into IntelliJ IDEA or the Eclipse IDE, the tool will install Gradle for you. If you are using another editor, you may need to install Gradle separately:

- [How to install gradle on Windows 10](https://www.onlinetutorialspoint.com/gradle/how-to-install-gradle-on-windows-10.html) 

**Note:** For now, use Gradle 6.8 or 6.7. There are some dependencies in the project that won't work with Gradle 7. 

## Cobol compiler 

Although Cobol Check is written in Java, you will need a Cobol compiler to work with it, as it generates Cobol source code containing test code that it produces by parsing test suites. Commercial Cobol compilers and IDEs are available, and their number is growing; we will not attempt to keep up with those developments on this page. If you have access to such tools, they will be fine for the purpose of contributing to Cobol Check. 

### Get GnuCOBOL from Arnold Trembley 

Arnold Trembley prepares Windows installers for GnuCOBOL. You can find various packagings of GnuCOBOL on [https://www.arnoldtrembley.com/GnuCOBOL.htm](https://www.arnoldtrembley.com/GnuCOBOL.htm). This method has worked well for team members who have installed a development stack on Windows.

The file you download is not a standard Windows installer. It's a self-extracting zip file disguised as a 7-Zip file. It does not create a subdirectory before extraction. It extracts the individual files directly into whatever directory you extract it into. 

Here is a suggested procedure:

1. Create a home directory for GnuCOBOL, such as \users\you\gnucobol. 
2. Rename the downloaded file from *.7z to *.exe. 
3. Move the file into the gnucobol home directory you created in step 1. 
4. Launch the *.exe and it will extract itself. 
5. Edit the Environment Variables for your Windows system. 
6. Edit the Path variable and add the gnucobol directory to it. 

This method of installing GnuCOBOL depends on environment variables set by the scripts distributed from Arnold's site. Assuming you have added the installation directory to the Path, you can set the variables in your command line session by running:

```shell 
set_env.cmd 
``` 

Until you do this, the system will not find the GnuCOBOL executable.

### Get GnuCOBOL from the GNU project

If you prefer to configure your own installation of GnuCOBOL, downloads and installation instructions are available from the [GnuCOBOL home page](https://gnucobol.sourceforge.io/). 

**Note:** The distribution archive contains Unix-style sources and makefile definitions. It is intended to be installed using Cygwin or MinGW. It is not a "native" Windows application. **We have not been successful in installing GnuCOBOL by this method.** If you figure out how to make this work, please update this documentation accordingly.

## IDE or text editor 

Many products are available that can support Java development. The primary development setup for Cobol Check uses JetBrains IntelliJ IDEA. If you prefer a different stack for working with Java, there are no blockers preventing you from using another IDE or editor. 

### IntelliJ IDEA 

Go to the [JetBrains site](https://www.jetbrains.com) and follow links to "Developer Tools" and "IntelliJ IDEA". Choose the Community Edition or a paid version, as you prefer. The download link will download an executable installer which you can run as per usual. 

### Eclipse 

Go to the [Eclipse installer page](https://www.eclipse.org/downloads/packages/installer) and follow the instructions to download the installer. When you run the installer, it will prompt you for a particular version of Eclipse, tailored for different kinds of development. For Cobol Check development, you need the "Eclipse IDE for Java Developers". However, if you already use Eclipse and have one or more other versions installed, you can use whatever version you have. 

### VSCode

Go to the [VSCode site](https://code.visualstudio.com) and choose the download for Windows. This downloads a Windows installer. Run the installer.

Start VSCode and go to the Extension Marketplace. Install the following: 

#### Java Extension Pack 

![VSCode Java Extension Pack](https://user-images.githubusercontent.com/3238886/109039274-73c3c280-7681-11eb-97e7-43b08a03258e.png)

#### Gradle Extension Pack 

![VSCode Gradle Extension Pack](https://user-images.githubusercontent.com/3238886/109039273-732b2c00-7681-11eb-835f-2ce86dc83788.png)

#### Git Extension Pack 

![VSCode Git Extension Pack](https://user-images.githubusercontent.com/3238886/109039271-732b2c00-7681-11eb-9e5c-107d79484416.png)

#### Cobol syntax highlighting, etc. 

If you will be configuring your environment both as to develop Cobol Check and also to do general Cobol development for mainframes, then follow the guidelines in the User Guide for setting up Cobol Check on Windows. If you are configuring this environment strictly for Cobol Check development, then you don't need to install all the extensions you would install to support Cobol development for mainframes. If you install both, you will see a warning when you start VSCode that redundant extensions are installed. You can dismiss that error message, as there is no harm. 

![VSCode Cobol extension from Bitlang](https://user-images.githubusercontent.com/3238886/109039269-732b2c00-7681-11eb-8407-597bf1b2aba8.png)

### Vim 

Go to the [Vim downloads page](https://www.vim.org/download.php) and download the "self-installing executable" for MS-Windows. Run the installer. Then you can configure Vim along the lines documented here: [Install NeoVim and Plugins (Unix and Linux)](https://github.com/neopragma/cobol-check/wiki/Install-NeoVim-and-Plugins-%28Unix-and-Linux%29).

## Language Support 

Cobol Check is internationalized. Windows comes with Unicode support, but not with support for various fonts and other features specific to particular languages. You may need to install language packs for the languages referenced in the Cobol Check test suite. 

Otherwise, some test cases will fail because Windows cannot map some of the Unicode characters to the default Windows code page. 

On Windows, open the Language Settings dialog. Choose "Add" to add a language pack.

![Windows Language Settings](https://user-images.githubusercontent.com/3238886/109039260-71616880-7681-11eb-835d-15e720f8a1cf.png)

Start typing the English name of the language you want to add, and the system will autocomplete the field and present the language in the list below the selection field. 

![Add a language pack](https://user-images.githubusercontent.com/3238886/109039262-71f9ff00-7681-11eb-8d1c-caa0a2ca6d04.png)

Press "Install" and wait for the system to install the language pack. 

![Select "Japanese"](https://user-images.githubusercontent.com/3238886/109039263-72929580-7681-11eb-9740-92d1fa043938.png)

![Japanese language pack added](https://user-images.githubusercontent.com/3238886/109039265-72929580-7681-11eb-9d45-1ee1e6b9a572.png)

Repeat this procedure for each language pack you need to install. 

### Set UTF-8 option 

Even after installing language packs, Java might not pick up the correct encoding. If you get an error complaining that characters can't be mapped to windows-1252, try setting the following environment variable: 

```shell 
set JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
``` 







