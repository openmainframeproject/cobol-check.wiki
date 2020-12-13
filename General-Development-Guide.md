[[Home]] -> [[Development Guide]]

* [[Design Goals]]
* [[Tips and Suggestions]]
* [[Contributing]]
* [[Coding Standards]]
* [[Versioning]] 
* [[I/O Handling]]
* [[Exception Handling]]
* [[Logging]]

## Central design goal 

The project is intended to support legacy Cobol application maintenance on IBM zSeries (mainframe) systems by enabling developers to work off-platform (that is, not directly on the mainframe) and to enjoy the benefits of fine-grained "microtest"-driven development at the level of individual Cobol paragraphs. Improvements you make to the code should either (a) enhance the product's ability to meet that goal, or at least (b) not degrade the product's ability to meet the goal. 

## Design approach 

The tool merges a text file containing test cases with the original Cobol source file to produce a copy of the Cobol program that has the test code embedded in it. This program must be compiled and executed to run the test suite. The reason for this approach is that mainframe Cobol was not designed to support dynamic instrumentation or runtime inspection. Therefore, an approach similar to testing tools for JVM and .NET languages will not work. 

## Prioritize readability over performance 

'Nuff said.

## Syntax for test suites 

We want the tool to be intuitive for Cobol programmers. Therefore, the syntax for test cases and test suites is designed to be Cobol-like or Cobol-ish. When you make enhancements that include changes to the test syntax, please keep this objective in mind. In particular, don't assume the target audience will be familiar with tools like JUnit, Rspec, or Jasmine. Also be alert to possible collisions with Cobol reserved words. 

Within reason, try to maintain backward compatibility from the perspective of programmers who have been using the https://github.com/neopragma/cobol-unit-test project. 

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

There are many options for Cobol programmers with respect to the appearance of source code. For instance, some prefer the period-per-sentence style and others the period-free style. Some prefer all caps, some lower case, and some mixed case. Some like to number their paragraphs and others don't. Because of the purpose of this project, we have to be style-agnostic. Our individual preferences are not important. The tool must support any and all styles of Cobol coding.

## Java coding conventions 

In general, we follow the Google conventions for Java code, as documented here: https://google.github.io/styleguide/javaguide.html

## Javadoc standards 

In general, we follow the Oracle standards for javadoc comments as documented here: https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html 

Differences with the Oracle standards:

 * @author Your Name (your github-id), include multiple authors as appropriate
 * @version - omit
 * @param - when not obvious, try to help IDEs display hints
 * @return - when not obvious, try to help IDEs display hints
 * @exception or @throws - for clarity when runtime exceptions are possible
 * @see - as appropriate
 * @since - required, just the number (e.g., 8 or 15)
 * @serial - as appropriate
 * @deprecated - include an explanation of what to do in place of the deprecated functionality 

It is not necessary to use javadoc in test code. 

## Versioning 

The project uses _semantic versioning_ as documented here: https://semver.org/. Please ensure any changes you make are backward-compatible within major version. When you deprecate something, do not remove it until the next major version. 
