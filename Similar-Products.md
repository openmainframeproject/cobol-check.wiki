[[Home]] -> [[General Information]] 

#### COBOL Unit 

COBOL Unit, known as CBU, is hosted on [Google Sites](https://sites.google.com/site/cobolunit/). It appears to be a pretty decent test harness. There are instructions for installing and using CBU on zOS, and there are active users. 

Like other unit testing tools for Cobol, this one does not appear to support isolated testing of individual Cobol paragraphs. It also appears not to have support for stubs/mocks. 

CBU has more moving parts than cobol-check, and is more cumbersome from the end-user perspective than cobol-check. 

On the plus side, it does not require the program under test to be modified, while cobol-check makes a modified copy of the program under test containing injected test code. Many developers would be uncomfortable depending on tests of a _copy_ of a program, but that seemed to be the best way to enable isolated testing of individual paragraphs.

**TODO:** Verify what the product can/cannot do by downloading it and trying it out. 

Note the project's original home on [SourceForge](https://sourceforge.net/projects/cobolunit/) is obsolete.  

#### JUnit on zOS Unix System Services

Unix System Services (USS) is an integral part of zOS. It enables us to use Unix and traditional mainframe tools together. Java is a first-class citizen on the mainframe. You can install any Java jars and use them. 

This means you can install JUnit or other Java unit test frameworks, as well as assertion libraries, mocking libraries, and so forth. IBM-supplied jars provide access to mainframe resources such as VSAM and DB2, so you can write JUnit tests that exercise any mainframe program and manipulate any mainframe resources. This does not quite provide the fine-grained level of testing of Cobol programs as it would do for Java programs, as Cobol does not natively provide any way to execute individual paragraphs independently of the whole program.

In addition, the majority of Cobol programmers never look at the USS "side" of the machine, although they have access to it by default. To them, it is a strange and foreign thing. They are unlikely to make much use of it to support automated testing of Cobol applications, because doing so requires a person to be pretty familiar with Java as well as Cobol, and with Unix as well as MVS. It is possible to run Java programs via JCL, but the whole Java world is unfamiliar to most mainframers. "Extra" work and learning are required to make this approach viable.

