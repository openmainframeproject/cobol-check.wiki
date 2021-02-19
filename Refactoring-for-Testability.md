[[Home]] -> [[About Unit Testing]] ->

This document was last updated on February 19, 2021.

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

In making their case for the value of tool support, proponents of TDD and smart IDEs can be so adamant that other developers who might be interested in refactoring their code are simply afraid to try. Proponents emphasize things that are helpful - a safety net of executable test cases, and development tools that perform refactorings safely - and others interpret their enthusiasm to mean it's _impossible_ to refactor unless those things are in place.

The truth is refactoring is not about tools. There are many more "disciplined techniques" for refactoring than are directly supported by IDEs. They are documented mainly in two books: Martin Fowler's _Refactoring: Improving the Design of Existing Code_ (two editions are available, one with examples in Java and the other with examples in JavaScript), and Joshua Kerievsky's _Refactoring to Patterns_. They are also documented online, in Fowler's [Refactoring Catalog](https://refactoring.com/catalog/) and Industrial Logic's [Refactoring to Patterns Catalog](https://www.industriallogic.com/xp/refactoring/catalog.html). 

Refactoring is a software engineering practice, and in the opinion of many professional developers it should be considered a fundamental practice, not an optional or "advanced" one. It is part of our job as software engineers, even if we are using tools that lack direct support for refactoring, and even if there is no executable unit test suite in place.

## Refactoring for testability 

There is some debate in the software community about the question of refactoring "just" or "merely" to improve testability. The value in having the ability to check the health of the code at any time is high. Even if it were true that no other value was obtained by refactoring with testability in mind, it would be worthwhile (in our view).

But when we refactor to improve testability, it seems there are almost always additional benefits. Code that follows generally-accepted software design principles tends to be testable in small units. When we experience difficulty in isolating small units of code for testing purposes, the reason is usually that the code does not follow sound design principles. 

By restructuring the code to comply more closely with software design principles, we are making it easier to understand and reducing the cost and risk of making changes to the application. The value goes well beyond "merely" testability.

## A Cobol example

Consider this snippet of Cobol code. Let's assume it comes from a batch program that prepares a sequential file containing invoice data for sales transactions. We're examining the parts of the code that compute the final invoice price. At the moment, our goal is to write test cases that verify the functionality for applying sales tax to the total sale amount. That's all. Just that bit of functionality.

Here's what we find to start with (we're making some assumptions about items defined in the Data Division, not shown):

```
       . . .
       PROCEDURE DIVISION.
       . . .
       CALCULATE-FINAL-INVOICE-AMOUNT.
           MOVE ZERO TO W-TOTAL-SALE-AMOUNT
           MOVE ZERO TO W-TAXABLE-AMOUNT
           MOVE ZERO TO W-NONTAXABLE-AMOUNT
           PERFORM 
                   VARYING LINE-ITEM-INDEX FROM 1 BY 1
                   UNTIL LINE-ITEM-INDEX > W-LINE-ITEM-COUNT
               IF LINE-ITEM-IS-TAXABLE(LINE-ITEM-INDEX)
                   ADD LINE-ITEM-EXTENDED-PRICE(LINE-ITEM-INDEX)
                       TO W-TAXABLE-AMOUNT
                   END-ADD
               ELSE
                   ADD LINE-ITEM-EXTENDED-PRICE (LINE-ITEM-INDEX)
                       TO W-NONTAXABLE-AMOUNT  
                   END-ADD
               END-IF
           END-PERFORM                
           ADD W-TAXABLE-AMOUNT W-NONTAXABLE-AMOUNT
               GIVING W-TOTAL-SALE-AMOUNT
           END-ADD    
           EXEC SQL
               SELECT SALES-TAX-RATE
                   INTO :SALES-TAX-RATE
                   FROM REFERENCE.TAXRATES
                   WHERE JURISDICTION = W-TAX-AUTHORITY
           END-EXEC
           IF SQL-CODE = NOT-FOUND
               MOVE 1 TO W-SALES-TAX-MULTIPLIER
           ELSE
               ADD 1 TO SALES-TAX-RATE 
               GIVING W-SALES-TAX-MULTIPLIER    
           END-IF
           MOVE SALES-TAX-RATE TO INV-SALES-TAX-RATE
           MULTIPLY W-TAXABLE-AMOUNT
               BY W-SALES-TAX-MULTIPLIER
               ROUNDED
               GIVING W-TOTAL-INVOICE-AMOUNT  
           END-MULTIPLY    
           ADD W-NONTAXABLE-AMOUNT
               TO W-TOTAL-INVOICE-AMOUNT
           END-ADD    
           WRITE INVOICE-FILE
               FROM W-INVOICE-RECORD
           END-WRITE
           .    
```

Assuming functionality of cobol-check that hasn't been implemented as of this writing, but that is in plan for development, we could write a test suite as follows:

```
       TESTSUITE "Check final invoice calculation for various tax rates"

       BEFORE-ALL
           MOCK INVOICE-FILE END-MOCK
           INITIALIZE LINE-ITEMS 
               REPLACING NUMERIC DATA BY 0
                         ALPHANUMERIC DATA BY SPACES
           MOVE 10 TO LINE-ITEM-EXTENDED-PRICE(1) 
           SET LINE-ITEM-IS-TAXABLE(1) TO TRUE              
           MOVE 5 TO LINE-ITEM-EXTENDED-PRICE(2) 
           SET LINE-ITEM-IS-TAXABLE(2) TO FALSE              
           MOVE 8.5 TO LINE-ITEM-EXTENDED-PRICE(3) 
           SET LINE-ITEM-IS-TAXABLE(3) TO TRUE              
           MOVE 4.5 TO LINE-ITEM-EXTENDED-PRICE(4) 
           SET LINE-ITEM-IS-TAXABLE(4) TO TRUE     
           MOVE 4 TO W-LINE-ITEM-COUNT         
       END-BEFORE-ALL

       TESTCASE "Sales tax for Dothan, AL (Houston County)"
           MOCK SQL TABLE REFERENCE.TAXRATES
               ON SELECT SALES-TAX-RATE 
                   MOVE 0.09 TO :SALES-TAX-RATE 
           END-MOCK
           CALCULATE-FINAL-INVOICE-AMOUNT 
           EXPECT W-TOTAL-INVOICE-AMOUNT TO BE NUMERIC 29.67

       TESTCASE "Sales tax for Ogden, UT (Weber County)"    
           MOCK SQL TABLE REFERENCE.TAXRATES
               ON SELECT SALES-TAX-RATE 
                   MOVE 0.0725 TO :SALES-TAX-RATE 
           END-MOCK
           CALCULATE-FINAL-INVOICE-AMOUNT 
           EXPECT W-TOTAL-INVOICE-AMOUNT TO BE NUMERIC 29.34
       . . .
       and more like this
```

At first glance, this doesn't look too bad. Cobol-check can (or will be able to) support our needs. We can mock the SQL call and the write to the output file, and we can supply test values for all the relevant Working-Storage items. 

But there are issues. 

A rule of thumb for unit test case design is that any single case should be concerned only with the elements pertinent to that case. Here, we are setting values for calculating the taxable and non-taxable subtotals on the invoice. That is out of scope for a test of the logic that applies sales tax to the final sale amount. All we really need are the taxable and non-taxable subtotals; it would be better to supply them as inputs to the test case rather than having the code under test calculate them. The current implementation creates a dependency between the test logic and the production logic. As a result, the test case is slightly less reliable that it could be.

Why do we have to include things that are out of scope for our intended test case? Because the production code doesn't follow certain software design guidelines. 

The most obvious is that the paragraph CALCULATE-FINAL-INVOICE-AMOUNT handles multiple _concerns_; that is, it violates the principle of _separation of concerns_. That single paragraph performs input-output operations as well as invoice calculations. That is the reason we have to mock the SQL call separately in each test case; a requirement that makes the test code harder to read. There may be a small performance hit as well, but that is probably negligible, and less important than readability anyway.

So, we need to tease the logic apart. We can do it by hand if we must. There are many different development tools one might use to work with Cobol code, and we can't speak for them all. We can note that the IBM editors _Cobol Editor_ and _zSystem LPEX Editor_ support several basic refactoring operations for Cobol source, including _Extract Paragraph_ and _Rename_, which are relevant to our example. 

Reference: [IBM: Refactoring source codes](https://www.ibm.com/support/knowledgecenter/en/SSQ2R2_14.1.0/com.ibm.etools.rdz.language.editors.doc/topics/czdcobolrefactor.html).

Other tools in this space may add refactoring support, or may have already done so by the time you read this. 

## Extract Paragraph refactoring 

Whether done manually or with the help of a development tool, we want to separate the four actions of the original paragraph into four paragraphs, each of which performs just one task. The result could look something like this:

```
       PROCEDURE DIVISION.
       . . .
       FINALIZE-INVOICE.
           PERFORM CALCULATE-PRE-TAX-INVOICE-AMOUNT
           PERFORM LOOKUP-SALES-TAX-RATE
           PERFORM CALCULATE-TOTAL-INVOICE-AMOUNT
           PERFORM WRITE-INVOICE-RECORD

       CALCULATE-PRE-TAX-INVOICE-AMOUNT.    
           MOVE ZERO TO W-TOTAL-SALE-AMOUNT
           MOVE ZERO TO W-TAXABLE-AMOUNT
           MOVE ZERO TO W-NONTAXABLE-AMOUNT
           PERFORM 
                   VARYING LINE-ITEM-INDEX FROM 1 BY 1
                   UNTIL LINE-ITEM-INDEX > W-LINE-ITEM-COUNT
               IF LINE-ITEM-IS-TAXABLE(LINE-ITEM-INDEX)
                   ADD LINE-ITEM-EXTENDED-PRICE(LINE-ITEM-INDEX)
                       TO W-TAXABLE-AMOUNT
                   END-ADD
               ELSE
                   ADD LINE-ITEM-EXTENDED-PRICE (LINE-ITEM-INDEX)
                       TO W-NONTAXABLE-AMOUNT  
                   END-ADD
               END-IF
           END-PERFORM                
           ADD W-TAXABLE-AMOUNT W-NONTAXABLE-AMOUNT
               GIVING W-TOTAL-SALE-AMOUNT
           END-ADD    

       LOOKUP-SALES-TAX-RATE.
           EXEC SQL
               SELECT SALES-TAX-RATE
                   INTO :SALES-TAX-RATE
                   FROM REFERENCE.TAXRATES
                   WHERE JURISDICTION = W-TAX-AUTHORITY
           END-EXEC
           IF SQL-CODE = NOT-FOUND
               MOVE 0 TO W-SALES-TAX-RATE
           ELSE
               MOVE SALES-TAX-RATE TO W-SALES-TAX-RATE 
           END-IF

       CALCULATE-TOTAL-INVOICE-AMOUNT
           ADD 1 TO W-SALES-TAX-RATE
               GIVING W-SALES-TAX-MULTIPLIER 
           END-ADD    
           MULTIPLY W-TAXABLE-AMOUNT
               BY W-SALES-TAX-MULTIPLIER
               ROUNDED
               GIVING W-TOTAL-INVOICE-AMOUNT  
           END-MULTIPLY    
           ADD W-NONTAXABLE-AMOUNT
               TO W-TOTAL-INVOICE-AMOUNT
           END-ADD    

       WRITE-INVOICE-RECORD.
           WRITE INVOICE-FILE
               FROM W-INVOICE-RECORD
           END-WRITE
           .           
```

With these changes in place, the test suite can be simplified: 

```
       TESTSUITE "Check final invoice calculation for various tax rates"

       BEFORE-ALL
           MOVE 18.5 TO W-TAXABLE-AMOUNT
           MOVE 9.5 TO W-NONTAXABLE-AMOUNT
       END-BEFORE-ALL

       TESTCASE "Sales tax for Dothan, AL (Houston County)"
           MOVE 0.09 TO W-SALES-TAX-RATE
           CALCULATE-TOTAL-INVOICE-AMOUNT 
           EXPECT W-TOTAL-INVOICE-AMOUNT TO BE NUMERIC 29.67

       TESTCASE "Sales tax for Ogden, UT (Weber County)"    
           MOVE 0.0725 TO W-SALES-TAX-RATE
           CALCULATE-FINAL-INVOICE-AMOUNT 
           EXPECT W-TOTAL-INVOICE-AMOUNT TO BE NUMERIC 29.34
```

You'll notice the most significant simplification is the elimination of the mocks. It's useful to have support for mocks in a testing tool, especially when we are working with existing applications. However, when we find our test cases depend heavily on mocks, it can be an indication that design improvement is possible. In this example, by separating the four concerns that were handled by the original paragraph under test, we find it's no longer necessary to depend on mocks. 

Another improvement is that we have narrowed the range of Cobol code that is executed in these test cases. In case of a test failure, we will have to examine less source code to understand why the failure occurred. 

It's a rule of thumb to avoid copying and pasting code, but in real life people do copy and paste test cases. The revised test cases are much simpler than the original ones, and therefore less susceptible to copy/paste mistakes. Any such mistakes will be easier to spot, too. 

Finally, the new test cases are more reliable than the original ones. Should the structure or element names in the REFERENCE.TAXTABLE table change, or the structure or element names in whatever copybook we're pulling in to map the data we get from the SELECT statement, our test cases for sales tax calculation will not be affected. Other tests, equally well-focused on the tax rate lookup functionality, would fail instead, pointing us directly to the problem with less effort and time on our part.

## Rename refactoring 

Many legacy Cobol application programs are quite long. Cobol is a verbose language to begin with, and over the years many application programs were designed monolithically; especially batch programs like the one in our example. 

To help themselves locate paragraphs in a long Procedure Division, programmers have adopted naming conventions that include some sort of prefix on the paragraph names. The paragraphs are organized within the source file in the alphabetical or numerical order of the prefixes. This is not something the compiler cares about; it is a convention to make it easier for humans to work with large programs. 

We can perform a _Rename_ refactoring - with or without tool support - to put prefixes on the paragraph names in this program. The result could look something like this, after we organize the paragraphs sequentially: 

```
       PROCEDURE DIVISION.
       , , ,
       3600-FINALIZE-INVOICE.
           PERFORM 3610-CALCULATE-PRE-TAX-INVOICE-AMOUNT
           PERFORM 8100-LOOKUP-SALES-TAX-RATE
           PERFORM 3630-CALCULATE-TOTAL-INVOICE-AMOUNT
           PERFORM 8400-WRITE-INVOICE-RECORD

       3610-CALCULATE-PRE-TAX-INVOICE-AMOUNT.    
           MOVE ZERO TO W-TOTAL-SALE-AMOUNT
           MOVE ZERO TO W-TAXABLE-AMOUNT
           MOVE ZERO TO W-NONTAXABLE-AMOUNT
           PERFORM 
                   VARYING LINE-ITEM-INDEX FROM 1 BY 1
                   UNTIL LINE-ITEM-INDEX > W-LINE-ITEM-COUNT
               IF LINE-ITEM-IS-TAXABLE(LINE-ITEM-INDEX)
                   ADD LINE-ITEM-EXTENDED-PRICE(LINE-ITEM-INDEX)
                       TO W-TAXABLE-AMOUNT
                   END-ADD
               ELSE
                   ADD LINE-ITEM-EXTENDED-PRICE (LINE-ITEM-INDEX)
                       TO W-NONTAXABLE-AMOUNT  
                   END-ADD
               END-IF
           END-PERFORM                
           ADD W-TAXABLE-AMOUNT W-NONTAXABLE-AMOUNT
               GIVING W-TOTAL-SALE-AMOUNT
           END-ADD    

       3630-CALCULATE-TOTAL-INVOICE-AMOUNT
           ADD 1 TO W-SALES-TAX-RATE
               GIVING W-SALES-TAX-MULTIPLIER 
           END-ADD    
           MULTIPLY W-TAXABLE-AMOUNT
               BY W-SALES-TAX-MULTIPLIER
               ROUNDED
               GIVING W-TOTAL-INVOICE-AMOUNT  
           END-MULTIPLY    
           ADD W-NONTAXABLE-AMOUNT
               TO W-TOTAL-INVOICE-AMOUNT
           END-ADD    

       8100-LOOKUP-SALES-TAX-RATE.
           EXEC SQL
               SELECT SALES-TAX-RATE
                   INTO :SALES-TAX-RATE
                   FROM REFERENCE.TAXRATES
                   WHERE JURISDICTION = W-TAX-AUTHORITY
           END-EXEC
           IF SQL-CODE = NOT-FOUND
               MOVE 0 TO W-SALES-TAX-RATE
           ELSE
               MOVE SALES-TAX-RATE TO W-SALES-TAX-RATE 
           END-IF

       8400-WRITE-INVOICE-RECORD.
           WRITE INVOICE-FILE
               FROM W-INVOICE-RECORD
           END-WRITE
           .    
```

The paragraph name prefixes and the order in which we shuffled the paragraphs reflect this convention. The prefixes imply that in our hypothetical situation, paragraphs in the 3600 range pertain to invoice calculations, and paragraphs in the 8000 range pertain to input-output operations. 

The test code has to be changed to use the new paragraph names, as well. Refactoring support in editors and IDEs will not do this for us, as cobol-check test cases are not really Cobol; they are Cobol-ish. 

```
       TESTSUITE "Check final invoice calculation for various tax rates"

       BEFORE-ALL
           MOVE 18.5 TO W-TAXABLE-AMOUNT
           MOVE 9.5 TO W-NONTAXABLE-AMOUNT
       END-BEFORE-ALL

       TESTCASE "Sales tax for Dothan, AL (Houston County)"
           MOVE 0.09 TO W-SALES-TAX-RATE
           3630-CALCULATE-TOTAL-INVOICE-AMOUNT 
           EXPECT W-TOTAL-INVOICE-AMOUNT TO BE NUMERIC 29.67

       TESTCASE "Sales tax for Ogden, UT (Weber County)"    
           MOVE 0.0725 TO W-SALES-TAX-RATE
           3630-CALCULATE-FINAL-INVOICE-AMOUNT 
           EXPECT W-TOTAL-INVOICE-AMOUNT TO BE NUMERIC 29.34
```

If you are coming from a background in object-oriented or functional languages, then this convention may be new to you. In procedural languages, it's customary to write high-level code at the top of the source file, and paragraphs/blocks/routines one level below that next, and paragraphs/blocks/routines one level below _that_ next, and so forth. In our example, 3600-FINALIZE-INVOICE would probably not be the top-level logic located at the top of the PROCEDURE DIVISION, but rather some subset of the program's logic.

It might look roughly like this: 

```
       PROCEDURE DIVISION.
           PERFORM 1000-INITIALIZATION 
           PERFORM 2000-PROCESS-INVOICE-DATA 
           PERFORM 4000-HOUSEKEEPING
           GOBACK
           .
       1000-INITIALIZATION. 
      * Open files, initialize Working-Storage, etc.
       . . .
       2000-PROCESS-INVOICE-DATA.
           SET END-OF-INPUT TO FALSE
           PERFORM WITH TEST BEFORE UNTIL END-OF-INPUT
               2100-READ-AND-VALIDATE-INPUT
               IF VALID-INPUT-RECORD
                   PERFORM 3000-CREATE-INVOICE 
               ELSE
                   PERFORM 7000-LOG-INPUT-ERRORS
               END-IF
           END-PERFORM
           .
           . . .
       3000-CREATE-INVOICE.
           PERFORM 3100-FOO
           PERFORM 3200-BAR
           PERFORM 3600-FINALIZE-INVOICE
           . . .
       etc.
```

A real-world program like this would have much more code and perform many more functions, so it is advisable to organize the source code in some rational way to facilitate reading and understanding. Programs of this general "shape" usually take in one or more sequential input files and write audit trail and error files as additional outputs besides the main output file. We're not showing all that in this example, as it would muddy the waters. The point is existing Cobol programs are likely to be much longer than the code you're accustomed to working with in other languages. To help us deal with that, we try to organize the procedural logic in a top-down way and to assign names that are easy to locate with a "find" command in any text editor.





