[[Home]] -> [[Development Guide]] -> [[General Development Guide]] -> 

Cobol-check runs as a precompiler. It merges the source code of the program under test with one or more test suites and test case management logic to produce a copy of the program under test that has all the test code embedded in it. The copy is then compiled and executed. 

Test case management code is inserted at the top of the Procedure Division of the program under test. It executes selected paragraphs within the program under test, as called-for in the test cases. In that way, cobol-check is able to exercise individual paragraphs without running the entire program. 

Test suites are coded in a Cobol-like DSL (domain-specific language) that is meant to be intuitive for Cobol programmers. Thus, test case syntax looks different from test cases written for xUnit-style frameworks in other programming languages. This is not an xUnit-style framework, as that approach will not work for mainframe-based procedural languages. 


![cobol-check-diagram](https://user-images.githubusercontent.com/3238886/103220362-4fe03c80-48dd-11eb-977c-6108551b0c46.png)


## Convention over configuration 

The simplest way to set up downloaded programs for testing is to place them in the directories where cobol-check expects to find them by default.  

``` 
project-root/ 
  |
  +-- src/main/cobol/
  |     |
  |     +-- copy/         <- copybooks
  |     | 
  |     +-- program1/ 
  |     |     |
  |     |     +-- program1.cbl 
  |     +-- PROGRAM2/ 
  |           |
  |           +-- PROGRAM2.CBL 
  |
  +-- src/test/cobol/ 
        |
        +-- program1/ 
        |     |
        |     +-- testfile1-1  
        |     | 
        |     +-- testfile1-2 
        |
        +-- PROGRAM2/ 
              |
              +-- testfile2-1  
              | 
              +-- testfile2-2 
```

Optionally, you can set different values in ```config.properties``` to control where cobol-check looks for files: 

``` 
application.source.directory 
application.
test.suite.directory
```



## Cobol coding styles 

One of the strengths of the IBM zSeries family of computers and the z/OS operating system is backward compatibility. However, a downside to backward compatibility is that organizations have not usually kept their Cobol code up to date as the language has evolved over the years. As a result, we find every style of Cobol source code that has ever existed still in production in most large organizations.

In addition, mainframes are used in very large organizations, both public and private, in which privacy and security are high priorities. The working environment of mainframe programmers has been "closed" as opposed to the "open" world of the Internet and Open Source. A result of that is different coding conventions and norms were developed in different organizations. 

Any tool intended for general use with existing Cobol source programs has to be able to handle any and all possible Cobol coding conventions. It is not acceptable for us to require the user to change their source code to accommodate any particular coding style. This means cobol-check has to work with variations in case and handle programs that have a period at the end of each sentence as well as those that have a period only at the end of each paragraph or only at the end of the Procedure Division. Yet another difference is the use of Copy statements in the Procedure Division. In some organizations, this is considered a bad practice, while in others it is considered normal and a practical way to achieve source-level code re-use. 

Cobol-check cannot have an "opinion" about any of these differences in coding style. It cannot overlook any tokens when parsing a source program because of such differences in style.

## Testing a subprogram 

To test a subprogram, it is necessary for the user to write a trivial driver (a main program) to call the subprogram. Cobol-check does not attempt to build a driver automatically or to deal with the Linkage Section in any special way. That level of manipulation of the code under test might result in unintended behaviors that yield unreliable test results. 

## Copybook expansion 

Cobol-check generates the test copy of the program under test before the Cobol compiler runs. That means Copy statements are not expanded at the time cobol-check parses the source code. For many test suites, this will cause no issues. However, if a test case refers to a data item that is defined in a copybook, or exercises code that is defined in a copybook, cobol-check needs those copybooks expanded prior to compilation. This is the reason for the ```copybook-expansion``` option in config.properties. 

## All batch I/O is stubbed 

Consistent with the guideline that a _unit test_ or _microtest_ does not touch any files or databases (or indeed _any_ external dependencies of the code under test), Cobol Check removes all I/O-related code from the program under test. As test cases may refer to data items defined in the File Section, Working-Storage Section, Local-Storage Section, or Linkage Section that describe record layouts, we must ensure such data items are accessible to the generated test program at run time. 

### Environment Division, Input-Output Section

The Select clause of the File-Control paragraph specifies the internal and external identifiers of each file. It has contents like this: 

```
       FILE-CONTROL.
           SELECT INPUT-FILE ASSIGN TO INFILE
               ORGANIZATION SEQUENTIAL
               ACCESS MODE SEQUENTIAL
               FILE STATUS INPUT-FILE-STATUS.
           SELECT
               OUTPUT-FILE
               ASSIGN TO OUTFILE
               ORGANIZATION SEQUENTIAL
               ACCESS MODE SEQUENTIAL
               FILE STATUS IS
                   OUTPUT-FILE-STATUS.
```

Cobol-check does not need the external identifier, as no actual file I/O will occur during a test run. However, we need to capture the internal name as well as the name of the File Status data item for each file. Test cases may refer to the File Status item to set preconditions, to check expected results, or to specify the behavior of mocks. 

When working on the parsing logic, bear in mind the File Status sentence may or may not include the word "is," and may or may not be coded on a single source line. The Select sentence may also be coded across multiple source lines.

In most programs, the File Status item will be coded in the Working-Storage Section of the Data Division. However, in some cases a program may not have a Working-Storage Section, and the File Status item may be coded in the Local-Storage Section. In such cases, cobol-check inserts a Working-Storage Section header and copies the File Status item there. 

### Data Division, File Section 

Storage is allocated for data items coded in the File Section when each file is opened. As we are stubbing I/O operations, the files will never be opened during a test run. Therefore, cobol-check must copy the source lines for any 01-level (and subordinate) data items coded under an FD statement into a part of the program that is guaranteed to have storage allocated at run time. 

The File Section may contain entries that look like these examples: 

```
       FD  INPUT-FILE
       . . .
       01  INPUT-RECORD           PIC X(40).
```

```
       FD  INPUT-FILE
       . . .
       01  INPUT-RECORD.
           05 INPUT-FIELD         PIC X(20). 
       etc.    
```

```
       FD  INPUT-FILE
       . . .
       01  INPUT-RECORD.
           COPY INREC. 
```

```
       FD  INPUT-FILE
       . . .
       01  INPUT-RECORD.
           COPY INREC REPLACING ==:A:== BY ==IN-==.
```

```
       FD  INPUT-FILE
       . . .
       01  INPUT-RECORD.
           COPY INREC REPLACING ==:A:== BY ==IN-==.
       01  ALT-RECORD REDEFINES INPUT-RECORD.
           COPY INREC REPLACING ==:A:== BY ==ALT-==. 
```

```
       FD  INPUT-FILE
       . . .
       COPY INREC.
```

In addition, some programs will use lower-case or mixed-case. Cobol-check must recognize and handle all these variations gracefully. 

We copy these definitions into the Working-Storage Section of the generated test program. Storage is allocated for the Working-Storage area when the program is loaded. If the program under test has no Working-Storage Section, cobol-check adds the Working-Storage header. 

For recursive programs that have Local-Storage but not Working-Storage, it is safe to add a Working-Storage Section because the purpose of cobol-check is to exercise individual paragraphs. Cobol-check will not run the entire program recursively, so the behavior of a paragraph under test will not be any different when the data items it refers to are located in the Working-Storage Section. The only difference between Working-Storage and Local-Storage is that memory for Local-Storage is allocated separately for each invocation of a recursive program. The program will not be loaded that way during unit test runs. 

