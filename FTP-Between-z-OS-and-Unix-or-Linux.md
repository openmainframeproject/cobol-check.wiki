[[Home]] -> [[Development Guide]] -> [[Unix and Linux User Guide]] ->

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

## Character set translation issues 


