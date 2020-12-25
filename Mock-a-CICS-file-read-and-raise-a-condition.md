[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

_Note_: This is different from the proof-of-concept implementation. We believe this model is more intuitive for Cobol programmers and more flexible for unit test purposes. Cobol Check will set the EIB fields corresponding to the condition name. We need to consider how to handle asynchronous error management (HANDLE CONDITION) and synchronous error management (NOSUSPEND). Currently this model is documentation of a design idea. It is not implemented.

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ CONDITION IS NOTFND
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT CONDITION NOTFND TO BE RAISED
```

or 

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ CONDITION NOTFND
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT CONDITION NOTFND TO BE RAISED
```

or 

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ NOTFND
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT CONDITION NOTFND TO BE RAISED
```

or 

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ NOTFND
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT PARAGRAPH '3000-RECORD-NOT-FOUND' TO BE PERFORMED
```

or 

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ NOTFND
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT EIBRESP TO BE NUMERIC 13
```

or

```
    MOCK CICS DATASET WS-FILENAME-IN-FIELD 
        ON READ CONDITION IS NOTFND
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT CONDITION NOTFND TO BE RAISED
```

or

```
    mock cics dataset 'TheFileName'  
        on read condition is notfnd
    end-mock
    perform paragraph under test
    expect condition notfnd to be raised
```


