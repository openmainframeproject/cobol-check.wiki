[[Home]] -> [[User Guide]] -> [[General User Guide]] -> [[About Unit Testing]]

If you bring development experience on other systems to the mainframe environment and the Cobol language, then you are probably familiar with the idea of _refactoring_. In case this is unfamiliar to you, here are a couple of definitions and some advice:

* "Refactoring is the process of altering an application’s source code without changing its external behavior. The purpose of code refactoring is to improve some of the nonfunctional properties of the code, such as readability, complexity, maintainability and extensibility." - [Techopedia](https://www.techopedia.com/definition/3865/refactoring).
* "Refactoring is a disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behavior." - Martin Fowler, on [Refactoring.com](https://refactoring.com/).
* "Practical Refactoring" - Woody Zuill and Llewellyn Falco, [YouTube](https://www.youtube.com/watch?v=aWiwDdx_rdo) (video).
* A written summary of Practical Refactoring, and further insights - Andrea Goulet, [KonMari Your Code; Refactor Your Life](https://dev.to/corgibytes/konmari-your-code-refactor-your-life).
* Smells-to-Refactorings Cheat Sheet - Joshua Kerievsky and colleagues, [Industrial Logic](https://www.industriallogic.com/blog/smells-to-refactorings-cheatsheet/).

A great deal more information about refactoring is available in books, articles, blogs, videos, podcasts, and training courses. We will leave you to discover the resources that help you the most. 

## Concept 

Refactoring is a set of techniques you can follow step-by-step to modify the internal design or structure of source code safely. That simple statement seems to have been lost over the course of tool development in the last decade or so. Many practitioners of refactoring insist there are two hard prerequisites to refactoring code: 

* A suite of well-designed, fine-grained, executable unit test cases; and
* Built-in IDE support to guarantee "safe" refactorings. 

Those things are certainly helpful. In the test-driven-development (TDD) cycle _red-green-refactor_, the rule of thumb is to refactor only when the test suite is all green. 

Furthermore, test cases designed to verify the _behavior_ of the code without dependency on its _implementation details_ is recommended, as behavior-focused cases will not "break" as a result of refactoring. You will hear people speak of the unit test suite as a "safety net" for refactoring. This is true when the test cases are behavior-focused. 

## Is isn't about tools

If the tooling and the understanding of refactoring have advanced, then what has been "lost?" 

In making their case for the value of tool support, proponents of TDD and smart IDEs can be so adamant that other developers who might be interested in refactoring their code are simply afraid to try. 

The truth is refactoring is not about tools. There are many more "disciplined techniques" for refactoring than are directly supported by IDEs. They are documented mainly in two books: Martin Fowler's _Refactoring: Improving the Design of Existing Code_ (two editions are available, one with examples in Java and the other with examples in JavaScript), and Joshua Kerievsky's _Refactoring to Patterns_. They are also documented online, in Fowler's [Refactoring Catalog](https://refactoring.com/catalog/) and Industrial Logic's [Refactoring to Patterns Catalog](https://www.industriallogic.com/xp/refactoring/catalog.html). 

Refactoring is a software engineering practice, and in the opinion of many professional developers it should be considered a fundamental practice, not an optional or "advanced" one. It is part of our job as software engineers, even if we are using tools that lack direct support for refactoring, and even if there is no executable unit test suite in place.

## Refactoring for testability 



