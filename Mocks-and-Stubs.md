[[Home]] -> [[User Guide]] -> [[General User Guide]] -> 

Mocks and stubs are often used in automated functional checks to stand in for external dependencies of the code under test. In case this is unfamiliar to you, let's say briefly that a _stub_ does nothing, while a _mock_ exhibits some predefined behavior that the test case assumes the external resource will exhibit. 

## Stub vs. Mock

The definition of "does nothing" may be language-dependent. For example, in object-oriented languages a stub that stands in for a method call that returns an _int_ value will always return _zero_. A stub that stands in for a method that returns a _boolean_ value will always return _false_. A stub that stands in for a method that returns an object may return a [_null object_](https://en.wikipedia.org/wiki/Null_object_pattern) or simply a _null reference_, if the language supports it.

Cobol doesn't have _methods_ in the same sense as object-oriented languages (notwithstanding object Cobol features). A _stub_ in cobol-check will literally do nothing at all. The code under test will execute no Procedure Division statements in place of the stubbed logic. That means you can't count on a field containing zeroes or spaces or anything else in particular.

There is some nuanced discussion in the software community about what constitutes a stub vs. a mock. For instance, as of this writing the Wikipedia entry for [Method_stub](https://en.wikipedia.org/wiki/Method_stub) shows an example of a stubbed method that returns the value 28, not zero. This is not "wrong." It reflects the fact the definitions are not firm.

## Mocks in cobol-check

For our purposes, we will keep the definitions very basic. In cobol-check, stubs and mocks are the same. There is only one keyword, MOCK. There is no keyword, STUB. The conceptual difference is that a mock includes some behavior (Cobol statements) that a test case wants to happen as part of the conditions surrounding the test. 

In addition, in cobol-check a mock keeps track of the number of times the code under test invokes it. Our test cases can then check whether the result is as expected, as well as whether the mocked resource has been invoked some particular number of times during test execution. 

In cobol-check, we always specify MOCK even if our intent, conceptually, is to stub a resource.  

So, a stub looks like this:

```
    MOCK FILE MY-FILE
        ON OPEN STATUS IS FILE-NOT-FOUND
    END-MOCK
``` 

and a mock looks like this:

```
    MOCK FILE MY-FILE
        ON READ
            MOVE 'AAAAABBBBBCCCCCDDDDDEEEEE' TO WS-RECORD
    END-MOCK
```

## Should we use mocks? 





