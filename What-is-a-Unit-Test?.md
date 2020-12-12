[[Home]] -> [[User Guide]] -> [[General User Guide]] -> [[About Unit Testing]]

The term _unit test_ has no standard definition. Different people have different ideas in mind when they use the term. 

## What is a unit?

Cobol-check is mainly concerned with supporting existing (legacy) mainframe applications. In the mainframe world, a _unit_ of code is usually considered to be a _load module_ - what other people call an _executable_. IBM's zUnit product, for unit-testing mainframe programs, considers a load module as the "unit" to be tested. Reference: [IBM: z/OS Automated Unit Testing Framework (zUnit) Overview](https://www.ibm.com/support/knowledgecenter/SSQ2R2_14.2.0/com.ibm.etools.rdz.zunit.doc/topics/c_zunit_overview.html). 

Mainframers use the term _compilation unit_ to refer to the set of sources that are compiled together, and the term _run unit_ to refer to the set of object-code artifacts that are executed together. They generally do not think in terms of testing finer-grained subsets of code in isolation, as we do with other languages on other platforms. The reason is the system was never designed to allow bits and pieces of procedural-language programs to run separately from the program of which they are a part.

When unit testing code in Java, C#, Python, Ruby, and other object-oriented languages, we consider a single _method_ to be a _unit_, and a single logical path through that method to be a suitable _unit test case_. For functional languages and general languages that have functional programming features, like JavaScript or F#, a _module_ or a single _function_ might be considered a _unit_ of code.

Unit test code can invoke a single method or function alone, and check the result of the call. Cobol does not offer a built-in way to do the equivalent: To invoke a single paragraph alone, and check the result of the perform.

## Cobol-check design intent

One of the main design goals of cobol-check is to enable mainframe Cobol programmers to test (check) individual paragraphs in Cobol programs in isolation, without having to execute the entire program. This is conceptually similar to checking a single Java method, although the implementation of Cobol paragraphs is different from the implementation of Java methods.

## What is a unit test _not_?

Michael Feathers came up with a list of characteristics that indicate a test case is _not_ a unit test [A Set of Unit Testing Rules (Michael Feathers)](https://www.artima.com/weblogs/viewpost.jsp?thread=126923). He writes:

A test is not a unit test if:

* It talks to the database
* It communicates across the network
* It touches the file system
* It can't run at the same time as any of your other unit tests
* You have to do special things to your environment (such as editing config files) to run it.

## What does a Cobol unit test look like? 

Using IBM's zUnit, what you see is a GUI application running on Windows. It's the front-end for zUnit, which generates test cases based on the source code of the program under test. You can then use GUI operations to configure test data and other attributes of the test case. But you don't directly write, or even _see_, the test case itself. Reference: [IBM: z/OS Automated Unit Testing Framework (zUnit) Samples](https://www.ibm.com/support/knowledgecenter/en/SSQ2R2_14.1.0/com.ibm.etools.rdz.zunit.doc/topics/c_zunit_samples.html). 

The developer experience is similar using Compuware's Topaz for Total Test product. Reference: [Compuware: Topaz for Total Test](https://www.compuware.com/topaz-for-total-test-automation/). 



