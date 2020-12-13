[[Home]] -> [[General Information]] 

This section is not about cobol-check. Cobol-check is strictly for unit testing (see [[What is a Unit Test?]] for more information).

We often get questions about how to automate "unit testing" for mainframe applications, when the scope of the testing is other than "unit testing." This is probably due to the fact the term _unit_ lacks a standard definition. Any "chunk" of code can be considered a "unit," and there are no wrong answers.

We are including this section to help people who need to automate checking of 

* whole programs or batch job steps, rather than individual Cobol paragraphs
* CICS applications with finer granularity than commercial tools support, or with less overhead than commercial tools require, or lower cost than commercial tools incur. 

## Unit and component testing

Due to the realities of mainframe languages and technology, the smallest unit of code that has been feasible to test in isolation is a whole executable. In fact, that is the reason for the cobol-check project. 

We consider that level of testing to be _component testing_ rather than _unit testing_. In most cases a Cobol program (or a program in any other language) is a _component_ of a larger application. It may be just one part of a run unit, and the whole run unit may be just one step in a batch job or one piece of a CICS application. 

Consider the canonical test automation pyramid or triangle, with some typical kinds of testing illustrated:

![test-automation-pyramid-604x513](https://user-images.githubusercontent.com/3238886/102021934-c22f1980-3d40-11eb-9fca-2d085b22649a.png)

It's rare for a Cobol program _as a whole_ to be a single "unit" in the sense we mean when we talk about unit testing and test-driven development. For that to be true, the program would have to be designed as a subprogram that performed just a single, small operation; similar  in scope and purpose to a _function_ in other languages. 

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

Thus, the _Arrange_ step in the test case may comprise multiple job steps, often including utilities such as IEFBR14, IEBCOPY, and IDCAMS. 

The JCL for the _Act_ step in a test job is the same as the JCL for the step under test in the production job. The only difference is the program under test accesses fake resources instead of real ones. 

The _Assert_ step can consist of one or more job steps that perform whatever comparisons you need to perform between the expected and actual outputs from the program under test. For many common batch jobs, a utility like SuperC or SuperCE is sufficient. Those utilities are similar to a _diff_ command on Unix or Linus. They ship as part of ISPF, but they can be used in batch mode without reference to ISPF. 

For more-complicated situations, you can write a verification program that performs database queries or multi-level VSAM file reads to compare the actual and expected outputs. 

To plug your test jobs into the enterprise CI/CD pipeline, you can use the facilities provided for an on-platform pipeline or you can include a step at the end of each test job to NDM or FTP the test results to an off-platform server. In either case, it is a trivial effort. 

The point is that you don't need any additional tools beyond what ships with your zOS system to support this level of test automation. The effort to create test data and to write a few trivial programs to setup test cases and check test results is minor, and may well be less trouble than learning to use a complicated "enterprise" testing product. 

## Testing CICS programs 



