[[Home]] -> [[User Guide]] -> 

This document was last updated on February 11, 2021.

We do not provide or support development stacks for Cobol programming. Cobol Check is a standalone application that does not depend on your development stack. 

Several stacks are available, and more are being developed as interest in the mainframe platform grows. Here are some we know of: 

#### Traditional
* Compiler: IBM Enterprise COBOL 
* Editor: TSO/ISPF OEDIT 
* Cobol Check support: Planned, but not currently available

#### Roll your own
* Compiler: [GnuCOBOL](https://gnucobol.sourceforge.io/)
* Editor: [VSCode](https://code.visualstudio.com/) 
  *  Cobol language support: [COBOL (bitlang)](https://marketplace.vscode.pro/cobol) 
* File transfer - up to you (typically using FTP)
* Terminal emulation - up to you (any TN3270 product)

#### IBM z Open Editor setup
* Editor: [VSCode](https://code.visualstudio.com/) 
  * [IBM editor](https://marketplace.visualstudio.com/items?itemName=IBM.zopeneditor) and [Zowe](https://github.com/zowe) extensions for VSCode
* Requires Java 8 support 
* Requires back-end Zowe components to be installed on z/OS 
* You must be connected to the mainframe
* To use Cobol Check on your workstation with this setup, you must install a Cobol compiler

#### IBM Developer for z/OS
* Commercial product - see [Overview of IBM Developer for z/OS](https://www.ibm.com/support/knowledgecenter/SSQ2R2_14.2.0/com.ibm.etools.getstart.wsentdev.doc/topics/aintro.html)
* Microsoft Windows only
* Requires back-end components to be installed on z/OS
* You must be connected to the mainframe
* To use Cobol Check on Windows with this setup, you must install a Cobol compiler

#### Compuware Topaz Workbench
* Commercial product - see [Overview of Topaz Workbench](https://docs.compuware.com/kb/KB1905/HTML/TopazWorkbench_Install/Responsive%20HTML5/TopazWorkbench_Install/Overview/Overview.htm)
* Microsoft Windows only 
* Requires back-end components to be installed on z/OS
* You must be connected to the mainframe
* To use Cobol Check on Windows with this setup, you must install a Cobol compiler

#### Micro Focus Mainframe Express
* Commercial product - see [Overview of Mainframe Express](https://www.microfocus.com/en-us/products/mainframe-express-enterprise-edition/overview) 
* Microsoft Windows only 
* Requires back-end components to be installed on z/OS
* You must be connected to the mainframe
* To use Cobol Check on Windows with this setup, you must install a Cobol compiler

#### CA Development Environment for Z Systems
* Commercial product - see [Overview of CA Development Environment for Z Systems](https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-development-environment-for-z-systems/14-0/overview.html)
* Microsoft Windows only 
* Requires back-end components to be installed on z/OS
* You must be connected to the mainframe
* To use Cobol Check on Windows with this setup, you must install a Cobol compiler

