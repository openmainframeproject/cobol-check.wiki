[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

**Planned for release 0.0.1**

```
       TESTSUITE 'Batch program handles file not found condition correctly' 

       TESTCASE 'Verify processing when input file is not found' 
           MOCK INPUT-FILE
               ON OPEN
                   MOVE STATUS-FILE-NOT-FOUND TO FILE-STATUS
           END-MOCK
           PERFORM PARAGRAPH-UNDER-TEST
           EXPECT WS-ERROR-MESSAGE TO BE 'FILE INPUT-FILE NOT FOUND'
```