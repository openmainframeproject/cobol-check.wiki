[[Home]] -> [[User Guide]] -> [[Mocks and Stubs]] ->

This document was last updated on February 11, 2021.

Mocks and stubs are often used in automated functional checks to stand in for external dependencies of the code under test. In case this is unfamiliar to you, let's say briefly that a _stub_ does nothing, while a _mock_ exhibits some predefined behavior that the test case assumes the external resource will exhibit. 

## Stub vs. Mock

The definition of "does nothing" may be language-dependent. For example, in object-oriented languages a stub that stands in for a method call that returns an _int_ value will always return _zero_. A stub that stands in for a method that returns a _boolean_ value will always return _false_. A stub that stands in for a method that returns an object may return a [_null object_](https://en.wikipedia.org/wiki/Null_object_pattern) or simply a _null reference_, if the language supports it.

Cobol doesn't have _methods_ in the same sense as object-oriented languages (notwithstanding object Cobol features). A _stub_ in cobol-check will literally do nothing at all. The code under test will execute no Procedure Division statements in place of the stubbed logic. That means you can't count on a field containing zeroes or spaces or anything else in particular.

There is some nuanced discussion in the software community about what constitutes a stub vs. a mock. For instance, as of this writing the Wikipedia entry for [Method_stub](https://en.wikipedia.org/wiki/Method_stub) shows an example of a stubbed method that returns the value 28, not zero. This is not "wrong." It reflects the fact the definitions are not firm.

