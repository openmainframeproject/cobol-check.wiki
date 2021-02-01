[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] ->   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->     

**Note: File transfer details are handled for you if you are using a commercial developer stack or Zowe Explorer with an Open Source stack. This document pertains to setups in which you handle file transfer yourself.**
     
Your off-platform development environment needs an FTP client, and the z/OS instance you want to work with must have an FTP daemon active. 

Most companies will allow developers to have FTP access to development resources on the mainframe. If that is not permitted in the company where you're working, then ask the appropriate people what mechanisms are available for transferring files for off-platform development. 

A number of different configurations are possible for FTP on z/OS, and they affect some of the details of how you must connect. Therefore, we cannot tell you precisely what to enter when you connect to z/OS. Your employer will be able to provide you with that information. 

They will also provide you with an IP address and login credentials for the z/OS system. These will be the same credentials you use when you log in directly. 

Apart from the fact you must become familiar with z/OS naming conventions and how to navigate around on the system, the experience of using FTP with z/OS is very similar to using it on any other platform. You will see something more-or-less like this: 

```
ftp> open some.name.somewhere.com

Connected to some.name.somewhere.com.
220-FTPD1 IBM FTP CS V1R13 at some.name.somewhere.COM, 13:22:19 on 2021-11-29.
220 Connection will close if idle for more than 5 minutes.
User (some.name.somewhere.com:(none)): YOURUSERID
331 Send password please.
Password:
230 YOURUSERID is logged on.  Working directory is “YOURUSERID.”.
ftp>
. . .
```
You will need to learn where datasets are located on the z/OS system, what naming conventions are used, and any other details that are controlled on the z/OS side. We have no way of knowing exactly what those will be in your case. 

Through the FTP connection you can browse, edit, create, and delete datasets; examine the output from batch jobs; and submit jobs, depending on your access rights. 

## Codepage translation 

Default translation is between IBMLatin-1 EBCDIC on the z/OS side and (probably) ISO-8859-1 Latin on your development system. But there are many more possibilities than those, and you should check to see how the z/OS files are stored so you can transfer files without corrupting the data. 

On the client side of the FTP connection, you can set the code pages to be used for duration of your session with:

```
SITE SBD=(_ibm_codepage_,_your_codepage_)
```

So, if you have z/OS datasets in Korean EBCDIC (IBM codepage _IBM-933_) and you want to transfer them to Linux EUC-KR, you can enter:

```
SITE SBD=(IBM-933, EUC-KR)
```

Reference: [IBM Code Page Support](https://www.ibm.com/support/knowledgecenter/en/SSAL2T_8.1.0/com.ibm.cics.tx.doc/reference/r_code_pg_sprt.html)

## Binary data 

When transferring test datasets for off-platform integration testing, you must be aware of which fields in the records contain binary data and prevent EBCDIC-ASCII translation for those areas of each record. 

You may also have to ensure that logical fields within each record are left-shifted or right-shifted and padded appropriately for upload. 

Unfortunately, there is no standard or off-the-shelf way to handle these issues. 

The most typical case is a VSAM KSDS dataset. This type of dataset can be represented on other systems by an indexed file manager such as BerkeleyDB. The similarities are often sufficient to enable off-platform testing of Cobol programs that access such files. Be aware you may need to deal with file conversion details yourself, through some sort of program or script. 

## Gradle ftp task 

Kaleb Porter worked out a practical way to use VSCode with Gradle for off-platform development of z/OS Java applications. His Medium article is here: https://medium.com/@kalebporter/using-vscode-and-gradle-for-z-os-java-development-b1e52e744c73. 

He describes a Gradle ftp task that he developed to move Java files to z/OS. Something like this may be useful for general transfer of Cobol source files and other resource files between your off-platform development system and a z/OS host. 

```
task ftp << {
    ant {
        taskdef(
            name: 'ftp',
            classname: 'org.apache.tools.ant.taskdefs.optional.net.FTP',
            classpath: configurations.ftpAntTask.asPath
        )
        ftp(server: "host", userid: "user", password: "password", remoteDir: "dir") {
            fileset(dir: "project/src") 
        }
    }
}
```



