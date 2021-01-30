[[Home]] -> [[Development Guide]] ->

## No zOS support yet

As of this writing (December, 2020), the cobol-check tool has never been compiled or tested on a zOS system. Initial development efforts are aimed at implementing the functionality of [cobol-unit-test](https://github.com/neopragma/cobol-unit-test) under Linux. At that point, we want to extend the product to run on Unix, Windows, zOS, and possibly OS X. 

Cobol-check is written in Java. IBM provides libraries (jar files) to enable full access to zOS resources from Java programs. These libraries do not work on other platforms. When we are ready to proceed with testing the tool on zOS, we expect to make use of these libraries rather than manually handling fixed-length records and so forth on other platforms, as those things are native to zOS.

The expectation is we will extract I/O logic where necessary to enable injection of platform-specific I/O routines. For non-zOS systems, standard Java I/O libraries are sufficient.

* [IBM JZOS Toolkit API Docs](https://www.ibm.com/support/knowledgecenter/SSYKE2_7.0.0/com.ibm.java.zsecurity.api.70.doc/com.ibm.jzos/index.html)
* [IBM JZOS Batch Launcher and Toolkit](https://www.ibm.com/support/knowledgecenter/en/SSYKE2_8.0.0/com.ibm.java.zsecurity.80.doc/zsecurity-component/jzos.html)
* [JZOS Sample Code on GitHub](https://github.com/zsystems/java-samples) 

