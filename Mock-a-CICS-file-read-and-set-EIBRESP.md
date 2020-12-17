[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

_Note_: This pattern assumes the application code uses EXEC CICS READ DATASET NOHANDLE. Otherwise, the test case may yield a false positive, as all EXEC CICS commands are stubbed by cobol-check, to enable the tool to work outside the context of a live CICS environment. If the application code raises conditions, We recommend refactoring to place the command in a separate paragraph, which can then be mocked.

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ INTO WS-RECORD
            MOVE NOTFND TO EIBRESP
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT EIBRESP TO BE NOTFND
```