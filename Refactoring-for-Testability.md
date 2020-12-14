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

If the tooling and the understanding of refactoring have advanced, then what has been "lost?" 



