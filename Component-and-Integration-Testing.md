[[Home]] -> [[General Information]] ->

This section is not about cobol-check. Cobol-check is strictly for unit testing (see [[What is a Unit Test?]] for more information).

We often get questions about how to automate "unit testing" for mainframe applications, when the scope of the testing is other than "unit testing." This is probably due to the fact the term _unit_ lacks a standard definition. Any "chunk" of code can be considered a "unit," and there are no wrong answers.

We are including this section to help people who need to automate checking of 

* whole programs or batch job steps, rather than individual Cobol paragraphs
* CICS applications with finer granularity than commercial tools support, or with less overhead than commercial tools require, or lower cost than commercial tools incur. 

## Unit and component testing

Due to the realities of mainframe languages and technology, the smallest unit of code that has been feasible to test in isolation is a whole executable. In fact, that is the reason for the cobol-check project. 

We don't regard testing a whole program as "unit" testing; we consider it _component testing_. In most cases a Cobol program (or a program in any other language) is a _component_ of a larger application. It may be just one part of a run unit, and the whole run unit may be just one step in a batch job or one piece of a CICS application. 

Consider the canonical test automation pyramid or triangle, with some typical kinds of testing illustrated:

![test-automation-pyramid-604x513](https://user-images.githubusercontent.com/3238886/102021934-c22f1980-3d40-11eb-9fca-2d085b22649a.png)

It's rare for a Cobol program _as a whole_ to be a single "unit" in the sense we mean when we talk about unit testing and test-driven development. For that to be true, the program would have to be designed as a subprogram that performs just a single, small operation; similar  in scope and purpose to a _function_ in other languages. 

The conceptual equivalent of a unit for Cobol is a _paragraph_. If you are unable to run a single paragraph in isolation, then you are unable to write a "true" microtest or unit test.

The test automation pyramid adapted to mainframe systems looks something like this:

![test-automation-mainframe-604x380](https://user-images.githubusercontent.com/3238886/102022010-310c7280-3d41-11eb-987a-108a2042f869.png)

At the unit level, there's no built-in support for testing. That's what we're doing with cobol-check. 

## Testing a batch job step

Checking the behavior of a whole program is one step higher on the pyramid than unit testing. For that, we don't need any special tools. Everything we require is already available on the system. 

Here is a simplified flowchart of the steps required for a very basic test job for a single job step:

![component-test-batch](https://user-images.githubusercontent.com/3238886/102022226-a462b400-3d42-11eb-9bd2-1a90a986bc25.png)

Although the scope of the test case is larger than a unit test and the tools we use are different, the general structure is the same: _Arrange-Act-Assert_. 

The _Arrange_ step is the box labeled "Test Setup". In this example, setting up the preconditions for the test case involves creating an input file for the program and another file containing the output we _expect_ the program to produce, based on the input data we provide. 

We want these files to be created dynamically because they are subject to frequent change as we develop the program and continue to enhance and fix it through its production lifetime. 

In real life what we often do is organize our test data files in a PDS, and have the appropriate DD statements in the test jobstreams refer to the files relevant to each test case. 

These are all QSAM files. Many applications read and write VSAM files and/or databases. The setup step or steps in our test jobs need to do whatever is necessary to prepare the input data and expected output for the step we're testing. 

Thus, the _Arrange_ step in the test case may comprise multiple job steps, often including utilities such as IEFBR14, IEBCOPY, DB2 LOAD and COPY, and IDCAMS. 

The JCL for the _Act_ step in a test job is the same as the JCL for the step under test in the production job. The only difference is the program under test accesses fake resources instead of real ones. 

The _Assert_ step can consist of one or more job steps that perform whatever comparisons you need to perform between the expected and actual outputs from the program under test. For many common batch jobs, a utility like SuperC or SuperCE is sufficient. Those utilities are similar to a _diff_ command on Unix or Linux. They ship as part of ISPF, but they can be used in batch mode without reference to ISPF. 

For more-complicated situations, you can write a verification program that performs database queries or multi-level VSAM file reads to compare the actual and expected outputs. This can be anything runnable by a JCL EXEC statement or on the USS command line - Rexx, EasyTrieve, SAS, EXEC2, a "real" program in any language, a shell script. It doesn't amount to a massive application in its own right. 

To plug your test jobs into the enterprise CI/CD pipeline, you can use the facilities provided for an on-platform pipeline or you can include a step at the end of each test job to NDM or FTP the test results to an off-platform server, or to transfer the results via an API to an external server. In any case, it is a trivial effort. 

The point is you don't need any additional tools beyond what ships with your zOS system to support this level of test automation. The effort to create test data and to write a few trivial programs to setup test cases and check test results is minor, and may well be less trouble than learning to use a complicated "enterprise" testing product. And cobol-check is _not_ meant for this sort of testing.

## Test data 

People who have not done much automated testing before often ask about test data. In some companies, there's a separate team whose job is to create test data by copying data from production and modifying it to remove PII (Personally Identifiable Information) and other sensitive values. The process of requesting the data, waiting for it, and modifying test jobs to use it is often the largest bottleneck in the delivery system. 

In the end, using production or production-like data doesn't provide the level of confidence people assume it does. Running the same happy-path case a billion times doesn't really provide much useful information.

There are problems that can occur only at scale and only in production. You can't reproduce the conditions for these problems in a small-scale test environment. Besides, they are not caused by the program you want to test, but rather by dynamic conditions in the operating environment. For the narrow purpose of component-level test jobs, we needn't worry about scale. We need to be concerned with functionality.

The old rule of thumb, _zero, one, many_, is helpful here. Your test data files and database tables only need the data required to exercise the test cases you have designed. In general, if a program can handle zero, one, or many of "something" (for some definition of "something"), then it's probably more-or-less okay. Good enough, anyway, to proceed to the next stage of the CI/CD pipeline. Remember there will be other levels of automated checking as well as "true" testing by skilled humans. The universe doesn't depend solely on this single batch test job.

So, if your batch program consumes a sequential input file that may contain good or bad records, you need to know that the program functions as expected when a bad record comes before any good ones, when a bad record comes after all the good ones, and when a bad record comes in the midst of good ones. You need to know it handles an empty input file gracefully, as well as the cases when there are no good records at all, or no bad records at all. For that, you need perhaps a couple of dozen records, organized slightly differently across multiple test job steps. This is hardly burdensome to create and maintain using the plain vanilla facilities offered by zOS.

If, for some reason, you _do_ need to compare large output files, consider generating an MD5 checksum for each file and comparing the hashes. It can be much faster than stepping through two files line-by-line. This may be adequate to check for physically identical results, but maybe not for logically identical results. Just think about your situation and what you really need. 

Some people use SAS or AMASPZAP to generate checksums, but there are limits on the size of the data they can handle. If you really need EBCDIC MD5 for large datasets, there's an unofficial solution on the CBTTape download here: https://www.cbttape.org/. Look for File 900.

## Testing CICS programs 

Commercial products are available that can virtualize CICS, VSAM, DB2, and IMS resources. The main players in this space are IBM Developer for z/OS, Compuware's Topaz Workbench, Micro Focus' Mainframe Express, and CA Development Environment for Z Systems, as well as a number of service virtualization tools that don't claim to be comprehensive testing tools. 

The first three products mentioned also support unit testing. They have a different concept of the meaning of "unit" than we usually mean by it. They also tend to have different assumptions about _when_ unit test cases are written during the development cycle. The issues for unit testing are:

* They can't execute individual Cobol paragraphs in isolation, and
* They weren't designed to make it easy to write test cases before writing production code (indeed, conversations with a few people involved with those products suggest they don't even "get" that TDD implies test-first, which maybe it didn't years and years ago, but that was then and this is now). 

There are no issues using these products for testing "above" the unit level, as depicted in the pyramid diagram. 

If your employer has such a product available, then you're in good shape for testing your CICS applications at the "component" level and above. However, many large companies prioritize spending for emerging technologies and market-differentiating customer-facing technologies above spending to enhance their core legacy systems, even when those systems are critical to business success. In those environments, you're on your own. 

The good news is you don't need any additional tools to run CICS application programs in isolation. You _will_ probably need to invest some "sweat equity" in solving the problem. Further good news, then, is the fact this sort of work is fun.

Cobol check is intended to support mocking and stubbing CICS calls and DB2 calls in a way that enables you to run your "true" unit tests off-platform, with no running CICS environment. For "component" testing, you need to be in a live CICS environment regardless of the tools you're using. 

Without access to a service virtualization tool, you will have to roll your own test harness for CICS applications. This is a bit more involved than the setup on the batch side, but still not a major project. 

We have to make the assumption that development teams can spin up their own CICS regions for experimentation, learning, and development. If this is not permitted in your organization, there's a 90% chance the barriers are administrative rather than technical. Ask around and see if you can get at least limited permission to start a single-region CICS environment as a simple batch job, and keep your own CSD file for development and test purposes. 

As you will use the environment to run isolated component-level tests, it does not need access to other CICS environments or to any production data resources. You may need your own DB2 instance, and you will certainly need the ability to create and manage IDCAMS resources independently of the rest of the organization. If they can give you a dedicated mid-level qualifier and some DASD, you can experiment to discover practical testing solutions without having to stop and ask permission over and over again.

Generally, the test harness needs the following:

* An intuitive DSL for writing test cases. This can be based on the DSL developed for cobol-check, but would be even better if it were language-independent.
* A test driver to execute the test cases. This would be a straightforward CICS application program.
* A way to trap EXEC CICS commands issued by programs in the test region and mock out the commands that are specified in the currently-executing test case.
* A way to trigger a test run from outside the CICS environment. This makes it possible to include the component-level test suite for CICS to be included in automated test jobs/scripts.

The diagram below suggests a possible implementation approach. 

![component-test-cics](https://user-images.githubusercontent.com/3238886/102025451-3c699900-3d55-11eb-9fd2-f405c0fe6d18.png)

In the test CICS region, the Test Driver is the CICS application program that executes test suites. It knows how to parse the test DSL and provide the mock specifications to the XEIIN global exit. It also knows how to start the CICS applications under test using whatever means those applications are normally initiated. Metadata about the applications under test might have to be supplied somehow, such as a configuration file (not shown). This program can be written in any language that supports the CICS command-level interface.

The XEIIN global user exit receives control when a CICS program makes an EXEC CICS call. In this case, it will check whether the calling program is a CICS module and will not interfere with those calls. Then it will check whether the EXEC command is to be mocked. If so, it will supply the return values required by the test case and set the bypass bit to suppress execution of the command. This might include setting specified values in memory or raising a condition or forcing an abend.

This gives you a practical way to mock different EXEC CICS commands in each test case, allow a mixture of real and fake commands, and supply any return values, condition codes, and abend codes to the test program that each test case requires.

If your CICS environment is on zOS then you must write the exit program in assembly language. If your CICS environment is on AIX then you must write it in C.

CICS user exits are not usually written by application developers. You may have to explain the reasons for it to the appropriate authorities in your organization. 

Except for Task-Related User Exits (TRUE), CICS user exits are not particularly complicated. You have to be aware of certain conventions to avoid messing up the flow of control in the CICS environment, but otherwise this is not "heavy" assembly language programming. The details for each user exit are well-documented and you can find sample code that ships with your CICS distribution. 

* Reference: [IBM: Exit XEIIN](https://www.ibm.com/support/knowledgecenter/en/SSGMCP_5.4.0/reference/user-exits/dfha3df.html).
* Reference: [IBM: Writing global user exit programs](https://www.ibm.com/support/knowledgecenter/en/SSGMCP_4.2.0/com.ibm.cics.ts.doc/dfha3/topics/dfha33g.html).
* IBM Redbook: [CICS Transaction Server from Start to Finish](https://www.redbooks.ibm.com/abstracts/sg247952.html).

A Test Runner is a program that initiates the Test Driver from a non-CICS environment where the automated test scripts are triggered across all platforms. How you set this up depends on how you configure your continuous delivery pipeline. Some possible implementations are suggested in the diagram, including

* A batch program on zOS that uses EXCI to start the Test Driver. Reference: [IBM: External CICS Interface (EXCI)](https://www.ibm.com/support/knowledgecenter/en/SSGMCP_5.3.0/com.ibm.cics.ts.applicationprogramming.doc/topics/dfhp39z.html).
* A Java or .NET program running on Windows, Unix, Linux, or OS X that uses TS Gateway to start the Test Driver. Reference: [IBM: CICS Transaction Gateway for z/OS](https://www.ibm.com/support/knowledgecenter/SSZHJ2/welcome.html).
* Any program on any platform that uses a put to an MQ Series queue to start the Test Driver. Reference: [IBM Developer MQ Series](https://developer.ibm.com/components/ibm-mq/series/).

To reiterate, this is not really "unit" testing in the sense we mean the term. It's "component" testing. Useful and important, yes, but not the purpose of cobol-check.

The point is you don't have to buy enterprise-priced tools to test your CICS applications. You can build your own test harness in less time than the time you usually lose to manual testing in any given release cycle.


