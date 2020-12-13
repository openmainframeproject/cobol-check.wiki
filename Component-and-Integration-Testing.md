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

Checking the behavior of a whole program is one step higher on the pyramid than unit testing. For that, we don't need any special tools. Everything we require is already available on the system. 


