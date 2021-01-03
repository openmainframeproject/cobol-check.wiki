[[Home]] -> [[User Guide]] -> [[General User Guide]] -> 

Mocks and stubs are often used in automated functional checks to stand in for external dependencies of the code under test. In case this is unfamiliar to you, let's say briefly that a _stub_ does nothing, while a _mock_ exhibits some predefined behavior that the test case assumes the external resource will exhibit. 

## Stub vs. Mock

The definition of "does nothing" may be language-dependent. For example, in object-oriented languages a stub that stands in for a method call that returns an _int_ value will always return _zero_. A stub that stands in for a method that returns a _boolean_ value will always return _false_. A stub that stands in for a method that returns an object may return a [_null object_](https://en.wikipedia.org/wiki/Null_object_pattern) or simply a _null reference_, if the language supports it.

Cobol doesn't have _methods_ in the same sense as object-oriented languages (notwithstanding object Cobol features). A _stub_ in cobol-check will literally do nothing at all. The code under test will execute no Procedure Division statements in place of the stubbed logic. That means you can't count on a field containing zeroes or spaces or anything else in particular.

There is some nuanced discussion in the software community about what constitutes a stub vs. a mock. For instance, as of this writing the Wikipedia entry for [Method_stub](https://en.wikipedia.org/wiki/Method_stub) shows an example of a stubbed method that returns the value 28, not zero. This is not "wrong." It reflects the fact the definitions are not firm.

## All I/O is stubbed 

Cobol-check replaces all I/O-related Cobol statements with comments in the program under test. You can specify a mock in your test suite when you want specific behavior to occur when the program under test attempts an I/O operation, such as: 

- populating a Working-Storage area with the contents of a fake file record;
- simulating an I/O error, such as a "file not found" condition; 
- simulating a successful write operation; or
- counting the number of times the program under test attempted a particular I/O operation.

You may wonder how you can test against files when we stub all I/O operations. The answer is that tests that operate against files are not "unit" tests; they are functional tests of some sort, but they are at a higher level of abstraction than unit tests. See [[What is a Unit Test?]] for more information.

## Mocks in cobol-check

For our purposes, we will keep the definitions very basic. In cobol-check, stubs and mocks are the same. There is only one keyword, MOCK. There is no keyword, STUB. The conceptual difference is that a mock includes some behavior (Cobol statements) that a test case wants to happen as part of the conditions surrounding the test. 

In addition, in cobol-check a mock keeps track of the number of times the code under test invokes it. Our test cases can then check whether the result is as expected, as well as whether the mocked resource has been invoked some particular number of times during test execution. 

In cobol-check, we always specify MOCK even if our intent, conceptually, is to stub a resource.  

So, a stub looks like this:

```
    MOCK FILE MY-FILE
    END-MOCK
``` 

and mocks look like this:

```
    MOCK FILE FIRST-FILE
        ON OPEN 
            STATUS IS FILE-NOT-FOUND
        ON CLOSE
            STATUS IS NOT-OPEN
    END-MOCK

    MOCK FILE SECOND-FILE
        ON READ
            MOVE 'AAAAABBBBBCCCCCDDDDDEEEEE' TO WS-RECORD-AREA
    END-MOCK
```

## Should we use mocks? 

Proponents of sound software engineering practices often remind us excessive use of mocks in test cases may be an indicator the code under test needs to be refactored. In particular, the code under test is likely to violate the principle of [_Separation of Concerns_](https://en.wikipedia.org/wiki/Separation_of_concerns).

If you want more background information about this topic, Vasily Zukanov provides a good summary of the ongoing debate about mocks in his 2020 article, [To Mock, or Not to Mock, That is the Question](https://www.techyourchance.com/mocks-in-unit-testing/).

Cobol-check is mainly aimed at developers who must support existing Cobol business applications in an IBM mainframe environment. In that context, we are likely to find very large procedural programs designed monolithically. As a practical matter, there will be many situations in which we have no choice but to mock or stub resources that are outside the immediate scope of a unit-level check. 

When our test cases seem to be heavy with mocks, we may take it as a cue to refactor the code under test. We should go ahead and do so if we can, but refactoring may not always be feasible due to limitations in available tooling, time, or organizational constraints. 

Many of those who argue against the use of mocks live in a world where refactoring is well-supported by IDEs and code bases are not so very old that they may contain hidden business logic that is important to the enterprise. These factors are quite different in the mainframe world. So, we think this is not the best context for arguing against the use of mocks. Use mocks as needed, and refactor when you can.

## Lessons from the proof of concept project 

As of this writing, cobol-check does not yet support mocks at all. The current stage of development is to re-implement the basic functionality of the [proof of concept project](https://github.com/neopragma/cobol-unit-test). In some areas, we are implementing the functionality differently than the proof of concept, due to lessons learned. Support for mocks is one of those areas. 

The proof of concept has some issues with respect to mocking files in batch mode. The main issue is storage allocation for file record areas. If the program under test reads a file directly into the area defined in File Control, then storage for that area is allocated when the file is opened. Running the program off-platform, when we mock the file it is never really opened. Memory for that area may or may not be allocated, depending on the compiler. When running on-platform, we know the storage will not be allocated when we mock the file. 

Cobol-check must implement batch file mocks in a way that ensures we have storage allocated for record areas. 

For mocks of CICS commands, the proof of concept tries to identify the specific command by looking at all the arguments. This has proven to be a clumsy way to handle it. Cobol-check will mock the CICS resource, and then allow the user to specify behavior for each access to that resource using syntax like this: 

```
* This mocks every EXEC CICS READ DATASET command for dataset 'foo'

    MOCK DATASET 'foo' 
        ON READ  
            MOVE... 
            MOVE...
            SET...
            etc. 
    END-MOCK 

* You can specify conditions to be raised

    MOCK DATASET 'foo' 
        ON READ 
            CONDITION IS NOTFND 
        ON WRITE
            CONDITION IS DUPREC
    END-MOCK

* You can use less-verbose syntax if you prefer

    MOCK DATASET 'foo' 
        ON READ CONDITION NOTFND 
        ON WRITE DUPREC
    END-MOCK

* This mocks EXEC CICS READ DATASET 'foo' with a specific key value specified in RIDFLD 

    MOCK DATASET 'foo' 
        ON READ RIDFLD('keyvalue') 
            MOVE... 
            MOVE...
            SET...
            etc. 
    END-MOCK 

* This mocks EXEC CICS READNEXT DATASET 'foo' 
* Note EXEC CICS STARTBR DATASET 'foo' is also stubbed, because
* the resource 'foo' is the thing mocked, not just the READNEXT call.

    MOCK DATASET 'foo' 
        ON READNEXT RIDFLD(WS-FOO-KEY)     
            MOVE... 
            MOVE...
            SET...
            etc. 
    END-MOCK 
```
