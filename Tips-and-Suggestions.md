[[Home]] -> [[Development Guide]] -> [[General Development Guide]]

## Prioritize readability over performance 

'Nuff said.

## Syntax for test suites 

We want the tool to be intuitive for Cobol programmers. Therefore, the syntax for test cases and test suites is designed to be Cobol-like or Cobol-ish. When you make enhancements that include changes to the test syntax, please keep this objective in mind. In particular, don't assume the target audience will be familiar with tools like JUnit, Rspec, or Jasmine. Also be alert to possible collisions with Cobol reserved words. 

Within reason, try to maintain backward compatibility from the perspective of programmers who have been using the [proof of concept](https://github.com/neopragma/cobol-unit-test) project. 

However, if it is necessary to deviate from the existing design to achieve practical goals, then do so with appropriate documentation to help current users adapt their test suites. The existing user base is small, and there is no need to compromise future users to retain behavior that is only used by a few people.

## Issues 

Please feel free to add issues for desired features, bug fixes, general design improvement, platform-specific problems, and aspects of particular versions or "flavors" of Cobol that the project is not handling properly. 

## Pull requests 

Please add or modify test cases as appropriate for the changes you make. Whether you do this in a test-first fashion is your choice. The first thing we will do is merge your changes and run the test suite as-is. If any test case fails, the changes will be reverted.

It is also important to keep the documentation in sync with any changes you make. Please update the documentation (this wiki, for now) to reflect the changes you make to the code. This will be part of the pull request review. Don't worry about writing perfect English. Accurate content is the important thing. We can tweak the English if necessary.

## Cross-platform support 

It is a design goal of the project that the code should work on Unix, Linux, Windows, and zOS, and if possible OS X. Please keep this in mind when making changes to the code. This was the reason to choose Java as the programming language for the tool. It is a first-class citizen on all the target platforms.

## Cross-version support 

In most large IT shops where mission-critical Cobol applications exist, multiple versions of Cobol are in production. Please do not "break" functionality for one version of Cobol in the process of adding support for another version. We need to support Cobol as it is found "in the wild." 

## Cobol coding styles

There are many options for Cobol programmers with respect to the appearance of source code. For instance, some prefer the period-per-sentence style and others the period-free style. Some prefer all caps, some lower case, and some mixed case. Some like to number their paragraphs and others don't. Some write nested programs and others prefer subprograms. Some make extensive use of Procedure Division copybooks to achieve source-level code reuse. Because of the purpose of this project, we have to be style-agnostic. Our individual preferences are not important. The tool must support any and all styles of Cobol coding.


