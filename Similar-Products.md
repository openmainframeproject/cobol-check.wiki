[[Home]] -> [[General Information]] ->

This document was last updated on February 19, 2021.

## General observations

We have not discovered a unit-level test harness for Cobol that has _all_ the following characteristics:

* Intuitive _for Cobol programmers_, not necessarily for transplanted Java programmers
* Able to exercise individual Cobol paragraphs in isolation from the rest of the program under test
* Works across zOS, Windows, Linux, Unix, and OS X
* Able to mock or stub external resources such as CICS calls, DB2 calls, and datasets, as opposed to _virtualizing_ or _simulating_ them
* Does not require additional servers or other resources besides the developer's editor or IDE * 
* Designed with the mindset of a TDD practitioner rather than a test-after developer *

\* except COBOL Unit

## COBOL Unit 

COBOL Unit, known as CBU, is hosted on [Google Sites](https://sites.google.com/site/cobolunit/). It appears to be a pretty decent test harness. There are instructions for installing and using CBU on zOS, and there are active users. 

Like other unit testing tools for Cobol, this one does not appear to support isolated testing of individual Cobol paragraphs. It also appears not to have support for stubs/mocks. 

CBU has more moving parts than cobol-check, and is more cumbersome from the end-user perspective than cobol-check. 

On the plus side, it does not require the program under test to be modified, while cobol-check makes a modified copy of the program under test containing injected test code. Many developers would be uncomfortable depending on tests of a _copy_ of a program, but that seemed to be the best way to enable isolated testing of individual paragraphs.

**TODO:** Verify what the product can/cannot do by downloading it and trying it out. 

Note the project's original home on [SourceForge](https://sourceforge.net/projects/cobolunit/) is obsolete.  

## JUnit on zOS

Java is a first-class citizen on the mainframe. You can install any Java jars and use them. You can install JUnit or other Java unit test frameworks, as well as assertion libraries, mocking libraries, and so forth. Anything written in Java is fine.

IBM-supplied jars provide access to mainframe resources such as VSAM and DB2, so you can write JUnit tests that exercise any mainframe program and manipulate any mainframe resources. This does not provide the fine-grained level of testing of Cobol programs we want, as Cobol does not natively provide any way to execute individual paragraphs independently of the whole program.

In addition, the majority of Cobol programmers never look at the USS "side" of the machine, although they have access to it by default. To them, it is a strange and foreign thing. They are unlikely to make much use of it to support automated testing of Cobol applications, because doing so requires a person to be pretty familiar with Java as well as Cobol. It is possible to run Java programs via JCL, but even so, "extra" work and learning are required to make this approach viable.

## IBM zUnit

IBM's zDeveloper Environment comprises a very interesting and useful collection of tools built by IBM and/or acquired through purchases. The environment can support any sort of manual or automated testing from the integration level upward, and has facilities for virtualizing a range of services such as MQ Series queues, CICS LINKs, VSAM accesses, and DB2 calls.

This toolset includes a unit testing framework called zUnit, based on the xUnit architecture familiar to Java, C#, Python, and Smalltalk developers. While zUnit is a good implementation of xUnit for zOS, there are a few issues with it. 

First, the xUnit approach is intuitive to object-oriented programmers, but is foreign to mainframe programmers who are accustomed to procedural languages. Cobol programmers may reject the tool because it feels strange to them. The result is likely to be that development teams forego automated unit testing altogether, which defeats the purpose of obtaining the tool. One of the design goals of cobol-check is to make the tool intuitive _for Cobol programmers_, not necessarily for programmers familiar with NUnit, JUnit, PyUnit, and so forth.

Second, in order to force-fit the xUnit architecture into the zOS world, IBM implemented different aspects of functionality as separate modules. Test programs call various modules to invoke different functions of the test framework, such as setting up a test, running a test, asserting results, and tearing down a test. 

Conceptually, these calls are equivalent to calling the functions or methods of any other xUnit-based tool. However, in the zOS environment, structuring test cases around a series of calls is somewhat clumsy. If one wished to avoid the GUI-based test generator and write their own test cases, they would have to write four separate programs just to implement a single unit test case. The programs set entry point addresses and manipulate an arcane set of function arguments. The framework, in turn, calls the test programs at certain points. The result is test code whose purpose is not immediately obvious, and a tool that many would find too cumbersome to be valuable. 

To their credit, IBM mitigates the difficulty of using zUnit by providing a GUI-based application that hides the underlying complexity of the framework and allows developers to specify test cases by entering parameters and test values. The downside of this approach is that the need for a special IDE and GUI-based wizards adds even more complexity to the tool.

In addition, these tools are not designed to enable programmers to work on their code in isolation. They require connectivity to servers, such as an RD&T server and possibly a Greenhat server to support service virtualization.

Like other tools in this space, zUnit does not enable isolated testing of individual Cobol paragraphs. 

Reference: [IBM: z/OS Automated Unit Testing Framework (zUnit) Samples](https://www.ibm.com/support/knowledgecenter/en/SSQ2R2_14.1.0/com.ibm.etools.rdz.zunit.doc/topics/c_zunit_samples.html). 

## Compuware Topaz for Total Test 

Compuware's Topaz tool suite provides mainframe programmers with robust GUI-based tools for developing and testing mainframe applications. You work partially on-platform and partially off-platform, and you must have a live connection to a mainframe system while working. 

These tools provide a GUI interface and built-in "smarts" about the mainframe environment and the primary mainframe application programming langauges, including Cobol. You can create unit test cases through the tool by entering parameters and test values. 

Topaz for Total Test includes unit test support as well as support for other levels of automated testing (checking), and integration with several leading continuous integration servers so that you can include mainframe applications in your CI/CD pipeline. 

Like other enterprise-class testing tools, this one assumes the code you want to test already exists. That will be the case for legacy mainframe applications, so this is not an issue for our purposes. Using Compuware's Eclipse-based IDE, you are connected to a mainframe system while you work. You use a debugger to step through batch programs and select the data elements and routines you want to test. 

For CICS programs, you must run a live Xpediter debugging session on-platform via the Topaz Workbench IDE, which runs off-platform. The terminal emulator window for Xpediter appears as a pane in the Topaz Workbench IDE window. 

In either case, you tell the tool which external resources you want to virtualize, and it takes care of it for you. The test cases execute in batch mode and do not require a live CICS system. 

There are a number of attractive features here, but still you must write the code first and then interact with a debugging session in order to have the tool generate executable test cases for you. Compared to the typical developer workflow for languages like C#, Python, Ruby, or Java, this is relatively cumbersone. 

Like other tools in this space, Topaz for Total Test does not enable isolated testing of individual Cobol paragraphs. 

Reference: [Compuware: Topaz for Total Test](https://www.compuware.com/topaz-for-total-test-automation/). 

## Micro Focus Mainframe Express 

Micro Focus has a long history in the Cobol world, and deep experience in supporting cross-platform compatibility at the source level for mainframe Cobol development off-platform. 

Mainframe Express is explicitly aimed at mainframe application developers. It provides a suite of tools that runs on Microsoft Windows and that supports mainframe-compatible Cobol as well as Assembler, JCL, DB2, IMS TM and DB, zOS file formats, the zOS Sort utility, Rexx, JES2, JES3, and CICS. These are not the "real thing," but they enable downloaded Cobol programs to be developed and tested off-platform.

The main limitation of this product is the fact it only runs on Microsoft Windows. But if the tool meets your needs, it would be a very small cost indeed to set up a dedicated Windows box or VM to run it. Even so, many developers may not find the additional bother of having to run a Windows instance worth the payoff. Those who work for a large enterprise may be provided a Windows laptop by their employer, so this consideration would not be a factor.

Like other tools in this space, the Micro Focus Unit Testing Framework does not enable isolated testing of individual Cobol paragraphs. 

It also was not designed from the perspective of a test-driven development practitioner. Using it in a test-driven way requires additional effort. It has been our observation that tools requiring additional effort tend to be set aside, as developers want to focus their mental energy on solving problems rather than on wrangling tools. 

Reference: [Micro Focus: Mainframe Express Overview](https://www.microfocus.com/en-us/products/mainframe-express-enterprise-edition/overview)

Reference: [Micro Focus: The Micro Focus Unit Testing Framework](https://www.microfocus.com/documentation/enterprise-developer/ed231/Eclipse/GUID-56868D50-F836-4FA3-9255-8BCE6F895D1B.html)

## CA Development Environment for Z Systems 

This Windows-based product provides an IDE and ties in with other CA mainframe products, including CA InterTest, CA SymDump, CA Endevor, CA File Master Plus, and CA Mainframe Application Tuner. It requires products to be installed on the z/OS system as well as on the developers' Windows systems. 

The general approach and architecture of the product suite is similar to that of other competitors in this space. 

The main limitation is the fact it only runs on Microsoft Windows. But if the tool meets your needs, it would be a small cost to set up a dedicated Windows box or VM to run it. Even so, many developers may not find the additional bother of having to run a Windows instance worth the payoff. Those who work for a large enterprise may be provided a Windows laptop by their employer, so this consideration would not be a factor.

Like other tools in this space, the CA Development Environment for Z Systems does not enable isolated testing of individual Cobol paragraphs. 

It also was not designed from the perspective of a test-driven development practitioner. Using it in a test-driven way requires additional effort. It has been our observation that tools requiring additional effort tend to be set aside, as developers want to focus their mental energy on solving problems rather than on wrangling tools. 

Organizations that already have an investment in CA products might find this toolset easier to integrate than others. 

Reference: [CA: Development Environment for Z Systems](https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-development-environment-for-z-systems/14-0/quick-start.html)
